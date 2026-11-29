---
metaTitle: "OpenAuth.js: аутентификация в Next.js — руководство"
metaDescription: "Как настроить OpenAuth.js в Next.js: установка, провайдеры, защита маршрутов, сессии и middleware. Полное практическое руководство."
author: "Антон Ларичев"
title: "OpenAuth.js: аутентификация в Next.js"
preview: "Полное руководство по настройке OpenAuth.js в Next.js: провайдеры, сессии, защита маршрутов и middleware."
---

OpenAuth.js — это открытая библиотека для аутентификации, разработанная командой SST. Она предоставляет стандартизированный OAuth 2.0 / OIDC-сервер, который разворачивается как отдельный сервис или прямо в Next.js-приложении. В отличие от NextAuth.js (Auth.js), OpenAuth.js не привязан к конкретному фреймворку и работает как полноценный сервер выдачи токенов.

В этой статье рассмотрим, как подключить OpenAuth.js к Next.js-приложению на базе App Router, настроить провайдеры, защитить маршруты и работать с сессиями через JWT-токены.

## Концепция и архитектура

OpenAuth.js работает иначе, чем привычный Auth.js. Вместо хранения сессии в куки-файлах с зашифрованным объектом, он выдаёт стандартные JWT access- и refresh-токены через OAuth 2.0-поток. Это означает:

- Клиент получает `access_token` и `refresh_token`.
- Access-токен живёт короткое время (по умолчанию 30 дней для access, 1 год для refresh).
- Next.js-приложение валидирует токен на каждом запросе через публичный JWKS-эндпоинт OpenAuth.js.
- Никакой базы данных для сессий не нужно — токен самодостаточен.

Такая архитектура идеально подходит для приложений с несколькими клиентами (web, mobile, API), где единый сервер авторизации обслуживает всех.

## Установка зависимостей

```bash
npm install @openauthjs/openauth
```

Для Next.js-интеграции этого пакета достаточно — он содержит как серверную часть (issuer), так и клиентскую (client для валидации токенов).

## Настройка OpenAuth.js issuer

OpenAuth.js может работать как Route Handler внутри Next.js-приложения. Создаём файл для обработки всех запросов к `/auth`:

```typescript
// app/auth/[...all]/route.ts
import { issuer } from '@openauthjs/openauth'
import { GithubProvider } from '@openauthjs/openauth/provider/github'
import { GoogleProvider } from '@openauthjs/openauth/provider/google'
import { PasswordProvider } from '@openauthjs/openauth/provider/password'
import { MemoryStorage } from '@openauthjs/openauth/storage/memory'
import { subjects } from '@/lib/subjects'

const handler = issuer({
  storage: MemoryStorage(),
  subjects,
  providers: {
    github: GithubProvider({
      clientId: process.env.GITHUB_CLIENT_ID!,
      clientSecret: process.env.GITHUB_CLIENT_SECRET!,
    }),
    google: GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
    password: PasswordProvider(),
  },
  async success(ctx, value) {
    let userId: string

    if (value.provider === 'github') {
      userId = `github:${value.tokenset.access}`
    } else if (value.provider === 'google') {
      userId = `google:${value.tokenset.access}`
    } else {
      userId = `password:${value.email}`
    }

    return ctx.subject('user', { id: userId })
  },
})

export { handler as GET, handler as POST }
```

Функция `success` вызывается после успешной аутентификации через любой провайдер. Здесь вы формируете структуру subject — данные, которые будут зашиты в токен.

## Определение subjects

Subjects — это типизированная схема данных, которые хранятся в токене. OpenAuth.js использует библиотеку `valibot` для валидации:

```typescript
// lib/subjects.ts
import { object, string } from 'valibot'
import { createSubjects } from '@openauthjs/openauth/subject'

export const subjects = createSubjects({
  user: object({
    id: string(),
  }),
})
```

Subjects определяют контракт между сервером авторизации и клиентом. Добавьте сюда любые поля, которые нужны приложению: роли, план подписки, email.

## Настройка хранилища

Для production-среды `MemoryStorage` не подходит — данные теряются при перезапуске. OpenAuth.js поддерживает несколько адаптеров:

```typescript
// Хранение в Redis
import { CloudflareStorage } from '@openauthjs/openauth/storage/cloudflare'
import { DynamoStorage } from '@openauthjs/openauth/storage/dynamo'

// Или через @upstash/redis
import { RedisStorage } from '@openauthjs/openauth/storage/redis'
import { Redis } from '@upstash/redis'

const storage = RedisStorage(
  new Redis({
    url: process.env.UPSTASH_REDIS_REST_URL!,
    token: process.env.UPSTASH_REDIS_REST_TOKEN!,
  })
)
```

Для локальной разработки можно использовать `MemoryStorage`, для staging/production — Redis или DynamoDB.

## Создание клиента для валидации токенов

В Next.js-приложении нужен клиент, который будет проверять токены, выданные сервером:

```typescript
// lib/auth.ts
import { createClient } from '@openauthjs/openauth/client'
import { subjects } from './subjects'

export const client = createClient({
  clientId: 'nextjs-app',
  issuer: process.env.NEXT_PUBLIC_AUTH_URL ?? 'http://localhost:3000/auth',
})

export { subjects }
```

`clientId` — произвольная строка, идентифицирующая это приложение. `issuer` указывает на базовый URL сервера OpenAuth.js.

## Защита маршрутов через middleware

Middleware — центральная точка защиты маршрутов в Next.js. Здесь мы проверяем наличие и валидность токена:

```typescript
// middleware.ts
import { NextRequest, NextResponse } from 'next/server'
import { client, subjects } from '@/lib/auth'

const PUBLIC_PATHS = ['/auth', '/login', '/register', '/']

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl

  const isPublic = PUBLIC_PATHS.some(
    (path) => pathname === path || pathname.startsWith(`${path}/`)
  )

  if (isPublic) {
    return NextResponse.next()
  }

  const accessToken = request.cookies.get('access_token')?.value
  const refreshToken = request.cookies.get('refresh_token')?.value

  if (!accessToken && !refreshToken) {
    return NextResponse.redirect(new URL('/login', request.url))
  }

  try {
    const verified = await client.verify(subjects, accessToken ?? '', {
      refresh: refreshToken,
      fetch: (input, init) => fetch(input, init),
    })

    const response = NextResponse.next()

    if (verified.tokens) {
      response.cookies.set('access_token', verified.tokens.access, {
        httpOnly: true,
        secure: process.env.NODE_ENV === 'production',
        sameSite: 'lax',
        path: '/',
      })
      response.cookies.set('refresh_token', verified.tokens.refresh, {
        httpOnly: true,
        secure: process.env.NODE_ENV === 'production',
        sameSite: 'lax',
        path: '/',
      })
    }

    return response
  } catch {
    const response = NextResponse.redirect(new URL('/login', request.url))
    response.cookies.delete('access_token')
    response.cookies.delete('refresh_token')
    return response
  }
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|api/auth).*)'],
}
```

Метод `client.verify` автоматически обновляет access-токен через refresh-токен, если тот истёк. Если оба токена невалидны — редиректим на страницу логина.

## Получение данных пользователя в Server Components

Создаём вспомогательную функцию для чтения данных текущего пользователя:

```typescript
// lib/session.ts
import { cookies } from 'next/headers'
import { client, subjects } from './auth'

export async function getSession() {
  const cookieStore = await cookies()
  const accessToken = cookieStore.get('access_token')?.value
  const refreshToken = cookieStore.get('refresh_token')?.value

  if (!accessToken) return null

  try {
    const verified = await client.verify(subjects, accessToken, {
      refresh: refreshToken,
    })
    return verified.subject
  } catch {
    return null
  }
}
```

Использование в Server Component:

```typescript
// app/dashboard/page.tsx
import { getSession } from '@/lib/session'
import { redirect } from 'next/navigation'

export default async function DashboardPage() {
  const session = await getSession()

  if (!session) {
    redirect('/login')
  }

  return (
    <main>
      <h1>Добро пожаловать</h1>
      <p>Ваш ID: {session.properties.id}</p>
    </main>
  )
}
```

## Страница входа

Страница логина инициирует OAuth-поток через метод `client.authorize`:

```typescript
// app/login/page.tsx
import { client } from '@/lib/auth'
import { redirect } from 'next/navigation'

export default function LoginPage() {
  async function loginWithGithub() {
    'use server'
    const { url } = await client.authorize(
      `${process.env.NEXT_PUBLIC_APP_URL}/callback`,
      'code',
      { provider: 'github' }
    )
    redirect(url)
  }

  async function loginWithGoogle() {
    'use server'
    const { url } = await client.authorize(
      `${process.env.NEXT_PUBLIC_APP_URL}/callback`,
      'code',
      { provider: 'google' }
    )
    redirect(url)
  }

  return (
    <div>
      <h1>Вход в систему</h1>
      <form action={loginWithGithub}>
        <button type="submit">Войти через GitHub</button>
      </form>
      <form action={loginWithGoogle}>
        <button type="submit">Войти через Google</button>
      </form>
    </div>
  )
}
```

## Обработка callback

После успешной аутентификации провайдер редиректит на callback-маршрут. Здесь мы обмениваем code на токены:

```typescript
// app/callback/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { client } from '@/lib/auth'

export async function GET(request: NextRequest) {
  const url = new URL(request.url)

  const tokens = await client.exchange(
    url.toString(),
    `${process.env.NEXT_PUBLIC_APP_URL}/callback`
  )

  if (tokens.err) {
    return NextResponse.redirect(
      new URL(`/login?error=${encodeURIComponent(tokens.err.message)}`, request.url)
    )
  }

  const response = NextResponse.redirect(new URL('/dashboard', request.url))

  response.cookies.set('access_token', tokens.tokens.access, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    path: '/',
  })

  response.cookies.set('refresh_token', tokens.tokens.refresh, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    path: '/',
  })

  return response
}
```

## Выход из системы

```typescript
// app/api/logout/route.ts
import { NextResponse } from 'next/server'

export async function POST() {
  const response = NextResponse.redirect(
    new URL('/', process.env.NEXT_PUBLIC_APP_URL!)
  )

  response.cookies.delete('access_token')
  response.cookies.delete('refresh_token')

  return response
}
```

Кнопка выхода в Client Component:

```typescript
// components/logout-button.tsx
'use client'

export function LogoutButton() {
  async function handleLogout() {
    await fetch('/api/logout', { method: 'POST' })
    window.location.href = '/'
  }

  return (
    <button onClick={handleLogout}>
      Выйти
    </button>
  )
}
```

## Переменные окружения

Соберём все необходимые переменные в `.env.local`:

```bash
# URL приложения
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_AUTH_URL=http://localhost:3000/auth

# GitHub OAuth App
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Redis (для production)
UPSTASH_REDIS_REST_URL=https://...
UPSTASH_REDIS_REST_TOKEN=your_token
```

Для GitHub: создайте OAuth App по адресу `github.com/settings/developers`. В поле Callback URL укажите `http://localhost:3000/auth/github/callback`.

Для Google: создайте OAuth 2.0 Client ID в Google Cloud Console. Authorized redirect URI: `http://localhost:3000/auth/google/callback`.

## Аутентификация через email/пароль

OpenAuth.js поддерживает провайдер `PasswordProvider` для классической формы входа. Нужно реализовать адаптер для работы с вашей базой данных:

```typescript
// lib/password-adapter.ts
import { PasswordAdapter } from '@openauthjs/openauth/adapter/password'
import { db } from './db'
import { hash, verify } from 'argon2'

export const passwordAdapter = PasswordAdapter({
  async login(email, password) {
    const user = await db.user.findUnique({ where: { email } })
    if (!user) return false

    const valid = await verify(user.passwordHash, password)
    return valid ? { email: user.email } : false
  },

  async register(email, password) {
    const passwordHash = await hash(password)
    await db.user.create({
      data: { email, passwordHash },
    })
    return { email }
  },

  async changePassword(email, oldPassword, newPassword) {
    const user = await db.user.findUnique({ where: { email } })
    if (!user) return false

    const valid = await verify(user.passwordHash, oldPassword)
    if (!valid) return false

    const passwordHash = await hash(newPassword)
    await db.user.update({
      where: { email },
      data: { passwordHash },
    })
    return true
  },
})
```

## Сравнение с Auth.js

OpenAuth.js и Auth.js решают одну задачу, но по-разному:

| Критерий | OpenAuth.js | Auth.js |
|---|---|---|
| Архитектура | Независимый OAuth 2.0 сервер | Встроен в фреймворк |
| Токены | JWT access + refresh | Encrypted session cookie |
| Мультиклиент | Да (web, mobile, API) | Нет |
| Настройка | Больше кода | Меньше кода |
| Провайдеры | Ограниченный набор | Более 70 провайдеров |
| База данных | Не требуется для сессий | Опционально (для сессий) |

OpenAuth.js выигрывает в сценариях с несколькими клиентами или когда нужен собственный сервер авторизации. Auth.js проще в базовых сценариях.

## Итог

OpenAuth.js предлагает зрелый подход к аутентификации через стандартный OAuth 2.0 / OIDC протокол. Ключевые преимущества: независимость от фреймворка, стандартные JWT-токены, автоматическое обновление токенов и поддержка нескольких клиентов из коробки.

Основные шаги интеграции:
1. Развернуть issuer как Route Handler в `/app/auth/[...all]/route.ts`.
2. Определить subjects с типами данных токена.
3. Создать клиент для валидации токенов.
4. Настроить middleware для защиты маршрутов.
5. Реализовать callback-маршрут для обмена code на токены.

Освоить аутентификацию, авторизацию и другие продвинутые возможности Next.js можно на курсе [Next.js на PurpleSchool](https://purpleschool.ru/course/nextjs?utm_source=knowledgebase&utm_medium=text&utm_campaign=openauth-nextjs).