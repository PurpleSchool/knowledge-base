---
metaTitle: "Draft Mode в Next.js — черновой режим для CMS"
metaDescription: "Что такое Draft Mode в Next.js, как включить черновой режим для предпросмотра контента из headless CMS и как он работает с App Router."
author: "Антон Ларичев"
title: "Next.js черновой режим Draft Mode"
preview: "Draft Mode позволяет обходить статическую генерацию и рендерить страницы динамически для предпросмотра черновиков из CMS."
---

## Что такое Draft Mode

Draft Mode (черновой режим) — встроенный механизм Next.js, позволяющий временно переключить статически сгенерированные страницы на динамический рендеринг. Это необходимо, когда редактор контента хочет увидеть неопубликованные изменения прямо на сайте, не дожидаясь следующего билда.

Типичный сценарий: вы используете headless CMS (Sanity, Contentful, Strapi). Страницы генерируются при сборке через `generateStaticParams` и кешируются. Но черновики в CMS не попадут на сайт до следующего деплоя. Draft Mode решает эту проблему — когда он активен, Next.js игнорирует кеш и запрашивает данные напрямую, включая неопубликованный контент.

## Как это работает

Draft Mode основан на HTTP-куки. Когда пользователь посещает специальный маршрут (Route Handler), Next.js устанавливает зашифрованный куки на его браузер. При каждом последующем запросе Next.js проверяет наличие этого куки:

- Если куки есть — страница рендерится динамически, данные запрашиваются заново
- Если куки нет — обычное поведение, отдаётся статический кеш

Куки зашифрован и подписан, поэтому подделать его снаружи невозможно.

## Включение Draft Mode

Для активации нужно создать Route Handler, который вызовет `draftMode().enable()`.

```typescript
// app/api/draft/route.ts
import { draftMode } from 'next/headers'
import { redirect } from 'next/navigation'
import { NextRequest } from 'next/server'

export async function GET(request: NextRequest) {
  const { searchParams } = request.nextUrl

  const secret = searchParams.get('secret')
  const slug = searchParams.get('slug')

  if (secret !== process.env.DRAFT_MODE_SECRET) {
    return new Response('Invalid token', { status: 401 })
  }

  if (!slug) {
    return new Response('No slug provided', { status: 400 })
  }

  const draft = await draftMode()
  draft.enable()

  redirect(`/posts/${slug}`)
}
```

Маршрут принимает два параметра: секретный токен и slug страницы для редиректа. Токен сверяется с переменной окружения — это защита от случайной активации режима посторонними.

Добавьте переменную в `.env.local`:

```bash
DRAFT_MODE_SECRET=ваш-случайный-секретный-токен
```

Теперь запрос вида `/api/draft?secret=ваш-токен&slug=my-post` включит Draft Mode и перенаправит на `/posts/my-post`.

## Отключение Draft Mode

Аналогично создайте маршрут для выхода из чернового режима:

```typescript
// app/api/disable-draft/route.ts
import { draftMode } from 'next/headers'

export async function GET() {
  const draft = await draftMode()
  draft.disable()

  return new Response('Draft mode disabled')
}
```

После вызова этого маршрута куки удаляется и страницы снова отдаются из статического кеша.

## Проверка состояния Draft Mode на странице

Внутри серверных компонентов можно узнать, активен ли черновой режим, и загрузить соответствующие данные:

```typescript
// app/posts/[slug]/page.tsx
import { draftMode } from 'next/headers'
import { getPublishedPost, getDraftPost } from '@/lib/cms'

interface Props {
  params: Promise<{ slug: string }>
}

export default async function PostPage({ params }: Props) {
  const { slug } = await params
  const { isEnabled } = await draftMode()

  const post = isEnabled
    ? await getDraftPost(slug)
    : await getPublishedPost(slug)

  if (!post) {
    return <div>Пост не найден</div>
  }

  return (
    <article>
      {isEnabled && (
        <div className="draft-banner">
          Черновой режим активен —{' '}
          <a href="/api/disable-draft">выйти</a>
        </div>
      )}
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  )
}
```

Функция `draftMode()` в App Router возвращает Promise, поэтому используется `await`. Свойство `isEnabled` — булево значение, отражающее текущее состояние режима.

## Интеграция с headless CMS

Разберём полный пример интеграции с абстрактной CMS, поддерживающей черновики.

### Функции для получения данных

```typescript
// lib/cms.ts
const CMS_API_URL = process.env.CMS_API_URL!
const CMS_TOKEN = process.env.CMS_TOKEN!
const CMS_PREVIEW_TOKEN = process.env.CMS_PREVIEW_TOKEN!

export async function getPublishedPost(slug: string) {
  const res = await fetch(`${CMS_API_URL}/posts/${slug}?status=published`, {
    headers: { Authorization: `Bearer ${CMS_TOKEN}` },
  })

  if (!res.ok) return null
  return res.json()
}

export async function getDraftPost(slug: string) {
  // Preview token даёт доступ к черновикам
  const res = await fetch(`${CMS_API_URL}/posts/${slug}`, {
    headers: { Authorization: `Bearer ${CMS_PREVIEW_TOKEN}` },
    // Отключаем кеш Next.js для черновиков
    cache: 'no-store',
  })

  if (!res.ok) return null
  return res.json()
}
```

Ключевой момент: для черновиков используется `cache: 'no-store'`, чтобы Next.js не кешировал ответ. Для опубликованного контента кеш работает в штатном режиме.

### Настройка вебхука в CMS

В интерфейсе вашей CMS создайте ссылку для предпросмотра в формате:

```
https://ваш-сайт.ru/api/draft?secret=ваш-токен&slug={slug}
```

Теперь редактор нажимает кнопку «Предпросмотр» прямо в CMS и попадает на живой сайт с черновым контентом.

## Использование Draft Mode с generateStaticParams

Важный нюанс: когда Draft Mode активен, `generateStaticParams` не выполняется — страница всегда рендерится динамически. Это означает, что черновик несуществующего slug тоже можно просмотреть:

```typescript
// app/posts/[slug]/page.tsx
import { draftMode } from 'next/headers'

export async function generateStaticParams() {
  // Эта функция НЕ вызывается, когда Draft Mode активен
  const posts = await getPublishedPosts()
  return posts.map((post) => ({ slug: post.slug }))
}

export const dynamicParams = true

export default async function PostPage({ params }: Props) {
  const { slug } = await params
  const { isEnabled } = await draftMode()

  const post = isEnabled
    ? await getDraftPost(slug)
    : await getPublishedPost(slug)

  // ...
}
```

Настройка `dynamicParams = true` (значение по умолчанию) позволяет рендерить страницы с slug, которых нет в `generateStaticParams` — это нужно для предпросмотра совершенно новых материалов.

## Баннер чернового режима как компонент

Вынесите баннер в отдельный переиспользуемый компонент:

```typescript
// components/DraftModeBanner.tsx
import { draftMode } from 'next/headers'

export async function DraftModeBanner() {
  const { isEnabled } = await draftMode()

  if (!isEnabled) return null

  return (
    <div
      style={{
        position: 'fixed',
        bottom: 0,
        left: 0,
        right: 0,
        padding: '12px 24px',
        backgroundColor: '#f59e0b',
        color: '#1c1917',
        display: 'flex',
        justifyContent: 'space-between',
        alignItems: 'center',
        zIndex: 9999,
      }}
    >
      <span>Черновой режим включён — вы видите неопубликованный контент</span>
      <a
        href="/api/disable-draft"
        style={{ fontWeight: 600, textDecoration: 'underline' }}
      >
        Выйти из режима
      </a>
    </div>
  )
}
```

Добавьте его в корневой layout:

```typescript
// app/layout.tsx
import { DraftModeBanner } from '@/components/DraftModeBanner'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="ru">
      <body>
        {children}
        <DraftModeBanner />
      </body>
    </html>
  )
}
```

Теперь баннер будет автоматически появляться на любой странице, пока черновой режим активен.

## Безопасность

Несколько важных соображений по безопасности:

**Секретный токен.** Никогда не публикуйте `DRAFT_MODE_SECRET` в клиентском коде. Используйте только серверные переменные окружения (без префикса `NEXT_PUBLIC_`).

**Ограничение по IP.** В production можно дополнительно проверять, что запрос на активацию Draft Mode приходит с IP-адресов вашей CMS:

```typescript
// app/api/draft/route.ts
export async function GET(request: NextRequest) {
  const forwardedFor = request.headers.get('x-forwarded-for')
  const ip = forwardedFor?.split(',')[0].trim()

  const allowedIps = process.env.ALLOWED_CMS_IPS?.split(',') ?? []

  if (allowedIps.length > 0 && !allowedIps.includes(ip ?? '')) {
    return new Response('Forbidden', { status: 403 })
  }

  // остальная логика...
}
```

**Срок действия.** Куки Draft Mode не имеет встроенного срока действия — он действует до явного вызова `disable()` или до закрытия сессии браузера (куки сессионный). Это нормальное поведение для редакторского инструмента.

## Отличие от Pages Router

В Pages Router существовал аналогичный механизм — Preview Mode. Draft Mode пришёл ему на смену в App Router и отличается:

- API живёт в `next/headers` вместо контекста запроса
- Функция возвращает Promise и требует `await`
- Нет дополнительных данных `previewData` — передавайте параметры через URL или куки вручную
- Лучше интегрирован с серверными компонентами и кешированием App Router

## Итог

Draft Mode — элегантное решение для организации рабочего процесса редакторов. Статические страницы остаются быстрыми для обычных пользователей, а авторизованные редакторы получают возможность видеть изменения в реальном времени без пересборки проекта. Реализация занимает минимум кода: один Route Handler для включения, один для выключения, и несколько строк проверки `isEnabled` в компонентах страниц.

Чтобы глубже разобраться в Next.js App Router, системе кеширования и работе с серверными компонентами — записывайтесь на курс: [Next.js — полный курс на PurpleSchool](https://purpleschool.ru/course/nextjs?utm_source=knowledgebase&utm_medium=text&utm_campaign=nextjs-draft-mode)
