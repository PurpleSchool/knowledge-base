---
metaTitle: "Sitemap и robots.txt в Next.js App Router"
metaDescription: "Как создать динамический sitemap.ts и robots.ts в Next.js App Router. Примеры с TypeScript, мультисайтмапы и настройка краулеров."
author: "Антон Ларичев"
title: "Генерация sitemap.ts и robots.ts в Next.js"
preview: "Создаём sitemap.xml и robots.txt через специальные файлы Next.js App Router — статически и динамически с TypeScript."
---

## Зачем нужны sitemap.xml и robots.txt

Поисковые роботы — Google, Yandex, Bing — обходят сайты автономно. Файл `robots.txt` говорит им, куда можно заходить, а куда нет. Файл `sitemap.xml` предоставляет полный список URL сайта с метаданными: датой изменения, приоритетом, частотой обновления. Вместе они ускоряют и делают индексацию предсказуемой.

До App Router эти файлы либо клали в папку `public/` как статические ресурсы, либо генерировали через API-маршруты. Начиная с Next.js 13.3 появился более элегантный способ — специальные файлы метаданных `sitemap.ts` и `robots.ts` в папке `app/`.

## Файл robots.ts

### Статическая конфигурация

Создайте файл `app/robots.ts`. Next.js автоматически обработает его и выдаст по маршруту `/robots.txt`:

```typescript
import { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  return {
    rules: {
      userAgent: '*',
      allow: '/',
      disallow: '/private/',
    },
    sitemap: 'https://example.com/sitemap.xml',
  }
}
```

Результат по адресу `/robots.txt`:

```
User-Agent: *
Allow: /
Disallow: /private/

Sitemap: https://example.com/sitemap.xml
```

### Раздельные правила для разных ботов

Если нужно задать разные правила для разных краулеров, передайте массив в поле `rules`:

```typescript
import { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: 'Googlebot',
        allow: ['/'],
        disallow: ['/private/', '/admin/'],
      },
      {
        userAgent: ['Applebot', 'Bingbot'],
        allow: '/',
      },
      {
        userAgent: '*',
        allow: '/',
        disallow: '/private/',
        crawlDelay: 10,
      },
    ],
    sitemap: [
      'https://example.com/sitemap.xml',
      'https://example.com/sitemap-blog.xml',
    ],
    host: 'https://example.com',
  }
}
```

### Динамический robots.ts на основе среды

Часто нужно полностью закрыть сайт от индексации на staging-окружении:

```typescript
import { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  const isProduction = process.env.NODE_ENV === 'production'
  const baseUrl = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://example.com'

  if (!isProduction) {
    return {
      rules: {
        userAgent: '*',
        disallow: '/',
      },
    }
  }

  return {
    rules: {
      userAgent: '*',
      allow: '/',
      disallow: ['/api/', '/admin/', '/_next/'],
    },
    sitemap: `${baseUrl}/sitemap.xml`,
  }
}
```

## Файл sitemap.ts

### Статический sitemap

Создайте `app/sitemap.ts`. Файл должен экспортировать функцию, возвращающую массив объектов `MetadataRoute.Sitemap`:

```typescript
import { MetadataRoute } from 'next'

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: 'https://example.com',
      lastModified: new Date(),
      changeFrequency: 'yearly',
      priority: 1,
    },
    {
      url: 'https://example.com/about',
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.8,
    },
    {
      url: 'https://example.com/blog',
      lastModified: new Date(),
      changeFrequency: 'weekly',
      priority: 0.5,
    },
  ]
}
```

Результат по адресу `/sitemap.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com</loc>
    <lastmod>2024-01-01T00:00:00.000Z</lastmod>
    <changefreq>yearly</changefreq>
    <priority>1</priority>
  </url>
  ...
</urlset>
```

### Динамический sitemap с данными из API

Реальный сценарий — статьи блога, карточки товаров или страницы пользователей. Функция в `sitemap.ts` может быть асинхронной:

```typescript
import { MetadataRoute } from 'next'

type Post = {
  slug: string
  updatedAt: string
}

async function getPosts(): Promise<Post[]> {
  const res = await fetch('https://api.example.com/posts', {
    next: { revalidate: 3600 },
  })
  return res.json()
}

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const baseUrl = 'https://example.com'

  const posts = await getPosts()

  const postUrls: MetadataRoute.Sitemap = posts.map((post) => ({
    url: `${baseUrl}/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
    changeFrequency: 'weekly',
    priority: 0.7,
  }))

  const staticPages: MetadataRoute.Sitemap = [
    {
      url: baseUrl,
      lastModified: new Date(),
      changeFrequency: 'yearly',
      priority: 1,
    },
    {
      url: `${baseUrl}/blog`,
      lastModified: new Date(),
      changeFrequency: 'daily',
      priority: 0.9,
    },
  ]

  return [...staticPages, ...postUrls]
}
```

### Sitemap с несколькими языками (hreflang)

Next.js поддерживает добавление альтернативных ссылок для мультиязычных сайтов через поле `alternates`:

```typescript
import { MetadataRoute } from 'next'

const baseUrl = 'https://example.com'
const locales = ['en', 'ru', 'de'] as const

export default function sitemap(): MetadataRoute.Sitemap {
  const slugs = ['about', 'pricing', 'contact']

  return slugs.map((slug) => ({
    url: `${baseUrl}/en/${slug}`,
    lastModified: new Date(),
    alternates: {
      languages: Object.fromEntries(
        locales.map((locale) => [locale, `${baseUrl}/${locale}/${slug}`])
      ),
    },
  }))
}
```

## Несколько sitemap-файлов

### Разбивка по секциям

Когда сайт большой, один файл становится неудобным. Можно создать отдельные sitemap-файлы для разных разделов, разместив `sitemap.ts` в подпапках:

```
app/
  sitemap.ts           → /sitemap.xml
  blog/
    sitemap.ts         → /blog/sitemap.xml
  products/
    sitemap.ts         → /products/sitemap.xml
```

Каждый файл генерирует свой sitemap независимо. Главный `/sitemap.xml` можно оставить только со статическими страницами:

```typescript
// app/sitemap.ts
import { MetadataRoute } from 'next'

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    { url: 'https://example.com', priority: 1 },
    { url: 'https://example.com/about', priority: 0.8 },
  ]
}
```

```typescript
// app/blog/sitemap.ts
import { MetadataRoute } from 'next'

async function getBlogPosts() {
  const res = await fetch('https://api.example.com/blog')
  return res.json() as Promise<{ slug: string; updatedAt: string }[]>
}

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getBlogPosts()

  return posts.map((post) => ({
    url: `https://example.com/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
    changeFrequency: 'weekly' as const,
    priority: 0.7,
  }))
}
```

### Динамическое разбиение на страницы (sitemap index)

Если URL больше 50 000 или файл превышает 50 МБ, нужен sitemap index — файл, указывающий на несколько sitemap. Next.js поддерживает это через генерацию маршрутов:

```typescript
// app/sitemap/[id]/route.ts
import { NextResponse } from 'next/server'

const PAGE_SIZE = 1000

export async function GET(
  _request: Request,
  { params }: { params: { id: string } }
) {
  const page = parseInt(params.id, 10)
  const offset = page * PAGE_SIZE

  const res = await fetch(
    `https://api.example.com/products?offset=${offset}&limit=${PAGE_SIZE}`
  )
  const products = await res.json()

  const urls = products
    .map(
      (p: { slug: string; updatedAt: string }) =>
        `<url><loc>https://example.com/products/${p.slug}</loc>` +
        `<lastmod>${new Date(p.updatedAt).toISOString()}</lastmod></url>`
    )
    .join('')

  const xml = `<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
${urls}
</urlset>`

  return new NextResponse(xml, {
    headers: { 'Content-Type': 'application/xml' },
  })
}
```

Главный `sitemap.ts` превращается в sitemap index:

```typescript
// app/sitemap.ts
import { MetadataRoute } from 'next'

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const res = await fetch('https://api.example.com/products/count')
  const { count } = await res.json()

  const pageCount = Math.ceil(count / 1000)

  return Array.from({ length: pageCount }, (_, i) => ({
    url: `https://example.com/sitemap/${i}`,
    lastModified: new Date(),
  }))
}
```

## Кэширование и ревалидация

По умолчанию Next.js кэширует результат `sitemap.ts` при сборке (Static Generation). Для динамических данных укажите `revalidate`:

```typescript
import { MetadataRoute } from 'next'

export const revalidate = 86400 // 24 часа

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await fetch('https://api.example.com/posts').then((r) =>
    r.json()
  )

  return posts.map((post: { slug: string; updatedAt: string }) => ({
    url: `https://example.com/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
  }))
}
```

Если нужна полностью динамическая генерация без кэша:

```typescript
export const dynamic = 'force-dynamic'
```

## Проверка результата

После настройки убедитесь, что файлы доступны по ожидаемым адресам.

В режиме разработки:

```bash
curl http://localhost:3000/robots.txt
curl http://localhost:3000/sitemap.xml
```

Для проверки валидности sitemap воспользуйтесь XML-валидатором или инструментами Google Search Console — там же можно отправить sitemap на обработку вручную.

Чтобы убедиться, что Next.js действительно нашёл файлы метаданных, запустите сборку и проверьте вывод:

```bash
npm run build
```

В логах должны появиться строки:

```
Route (app)                   Size
/robots.txt                   0 B
/sitemap.xml                  0 B
```

## Частые ошибки

### Неверный базовый URL

Ситмап должен содержать абсолютные URL. Не используйте относительные пути:

```typescript
// Неправильно
{ url: '/blog/post-1' }

// Правильно
{ url: 'https://example.com/blog/post-1' }
```

Вынесите базовый URL в переменную окружения:

```typescript
const baseUrl = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://example.com'
```

### Забытый Content-Type

Когда вы создаёте sitemap вручную через `route.ts`, обязательно выставляйте заголовок `Content-Type: application/xml`. Без него браузеры и роботы могут неверно интерпретировать ответ.

### Дублирование URL

Если sitemap-файлы в подпапках дублируют URL из родительского sitemap, это не ошибка, но создаёт путаницу. Держите чёткое разделение: главный sitemap — только статические страницы, подпапки — только свои разделы.

---

Чтобы углубиться в возможности Next.js App Router — маршрутизацию, Server Components, кэширование и оптимизацию — смотрите курс на PurpleSchool: https://purpleschool.ru/course/nextjs?utm_source=knowledgebase&utm_medium=text&utm_campaign=nextjs-sitemap-robots