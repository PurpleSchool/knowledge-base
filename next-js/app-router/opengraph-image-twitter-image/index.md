---
metaTitle: "opengraph-image и twitter-image в Next.js App Router"
metaDescription: "Как настроить og:image и twitter:image в Next.js App Router — статические файлы и динамическая генерация через ImageResponse с примерами."
author: "Антон Ларичев"
title: "opengraph-image и twitter-image в Next.js"
preview: "Настройка социальных превью-изображений в Next.js: статические файлы, динамическая генерация через ImageResponse, иерархия маршрутов."
---

## Что такое opengraph-image и twitter-image

Когда пользователь делится ссылкой в социальной сети или мессенджере, платформа запрашивает страницу и ищет в её `<head>` специальные мета-теги протокола Open Graph и Twitter Cards. Именно эти теги определяют, какое изображение, заголовок и описание отобразятся в превью ссылки.

Ключевые мета-теги для изображений:

```html
<meta property="og:image" content="https://example.com/og.png" />
<meta name="twitter:image" content="https://example.com/twitter.png" />
<meta name="twitter:card" content="summary_large_image" />
```

Next.js App Router предоставляет встроенный механизм для управления этими тегами через файловые соглашения — без ручного прописывания мета-тегов в каждом компоненте.

## Статические файлы изображений

Самый простой способ задать изображение для социального превью — разместить файл с зарезервированным именем в нужной директории маршрута.

Поддерживаемые имена файлов:
- `opengraph-image` — для тега `og:image`
- `twitter-image` — для тега `twitter:image`

Поддерживаемые форматы: `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`.

Структура проекта для глобального изображения:

```
app/
  opengraph-image.png
  twitter-image.png
  page.tsx
  about/
    page.tsx
  blog/
    opengraph-image.png   ← переопределяет глобальное для /blog
    page.tsx
    [slug]/
      page.tsx
```

Next.js автоматически:
1. Обнаруживает файлы при сборке
2. Генерирует уникальный URL с хешем для кеш-инвалидации
3. Проставляет правильные мета-теги в `<head>` каждой страницы

Например, файл `app/opengraph-image.png` создаст следующий тег на всех страницах, у которых нет собственного переопределения:

```html
<meta property="og:image" content="https://example.com/opengraph-image.png?<hash>" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:image:type" content="image/png" />
```

Рекомендуемые размеры:
- Open Graph: **1200 × 630 пикселей** (соотношение сторон 1.91:1)
- Twitter summary_large_image: **1200 × 628 пикселей**

## Динамическая генерация изображений

Статический файл подходит для глобального брендинга, но для страниц блога, товаров или профилей нужны уникальные изображения с динамическим содержимым — заголовком статьи, именем пользователя, ценой товара.

Next.js поддерживает динамическую генерацию через специальный файл `opengraph-image.tsx` (или `.js`) с экспортом функции по умолчанию, возвращающей `ImageResponse`.

### Простой пример

Создадим динамическое og-изображение для главной страницы:

```tsx
// app/opengraph-image.tsx
import { ImageResponse } from 'next/og'

export const runtime = 'edge'

export const alt = 'PurpleSchool — онлайн-школа программирования'
export const size = {
  width: 1200,
  height: 630,
}
export const contentType = 'image/png'

export default async function Image() {
  return new ImageResponse(
    (
      <div
        style={{
          fontSize: 48,
          background: '#0f0f0f',
          color: '#ffffff',
          width: '100%',
          height: '100%',
          display: 'flex',
          flexDirection: 'column',
          alignItems: 'center',
          justifyContent: 'center',
          padding: '60px',
        }}
      >
        <div style={{ fontSize: 64, fontWeight: 700, marginBottom: 16 }}>
          PurpleSchool
        </div>
        <div style={{ fontSize: 32, color: '#a78bfa' }}>
          Онлайн-школа программирования
        </div>
      </div>
    ),
    { ...size }
  )
}
```

Несколько важных деталей:

- `export const runtime = 'edge'` — рекомендуется для быстрой генерации на Edge Runtime
- `export const alt` — текст для атрибута `alt` мета-тега
- `export const size` — размеры изображения, передаются в `ImageResponse` и в мета-теги
- `export const contentType` — MIME-тип генерируемого изображения

### Динамическое изображение для страниц блога

Реальный сценарий — уникальное изображение для каждой статьи с её заголовком:

```tsx
// app/blog/[slug]/opengraph-image.tsx
import { ImageResponse } from 'next/og'
import { getPostBySlug } from '@/lib/posts'

export const runtime = 'edge'

export const alt = 'Статья блога'
export const size = {
  width: 1200,
  height: 630,
}
export const contentType = 'image/png'

interface Props {
  params: Promise<{ slug: string }>
}

export default async function Image({ params }: Props) {
  const { slug } = await params
  const post = await getPostBySlug(slug)

  return new ImageResponse(
    (
      <div
        style={{
          background: 'linear-gradient(135deg, #1e1b4b 0%, #312e81 100%)',
          width: '100%',
          height: '100%',
          display: 'flex',
          flexDirection: 'column',
          justifyContent: 'flex-end',
          padding: '60px',
        }}
      >
        <div
          style={{
            fontSize: 14,
            color: '#a78bfa',
            textTransform: 'uppercase',
            letterSpacing: '0.1em',
            marginBottom: 16,
          }}
        >
          {post.category}
        </div>
        <div
          style={{
            fontSize: 52,
            fontWeight: 700,
            color: '#ffffff',
            lineHeight: 1.2,
            marginBottom: 32,
          }}
        >
          {post.title}
        </div>
        <div
          style={{
            display: 'flex',
            alignItems: 'center',
            gap: 12,
          }}
        >
          <div style={{ fontSize: 18, color: '#c4b5fd' }}>
            {post.author} · {post.readTime} мин чтения
          </div>
        </div>
      </div>
    ),
    { ...size }
  )
}
```

Функция получает `params` с параметрами маршрута — так же, как `page.tsx` или `layout.tsx`. Это позволяет загрузить данные конкретной страницы и использовать их в изображении.

### Подключение пользовательских шрифтов

По умолчанию `ImageResponse` использует встроенный шрифт. Чтобы применить кастомный шрифт, нужно загрузить его и передать в опции:

```tsx
// app/opengraph-image.tsx
import { ImageResponse } from 'next/og'

export const runtime = 'edge'
export const size = { width: 1200, height: 630 }
export const contentType = 'image/png'

export default async function Image() {
  const fontData = await fetch(
    new URL('../../public/fonts/Inter-Bold.ttf', import.meta.url)
  ).then((res) => res.arrayBuffer())

  return new ImageResponse(
    (
      <div
        style={{
          fontFamily: 'Inter',
          fontSize: 48,
          color: 'white',
          background: '#18181b',
          width: '100%',
          height: '100%',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
        }}
      >
        Привет, мир!
      </div>
    ),
    {
      ...size,
      fonts: [
        {
          name: 'Inter',
          data: fontData,
          style: 'normal',
          weight: 700,
        },
      ],
    }
  )
}
```

Файл шрифта читается относительно модуля через `import.meta.url` — это работает как на Edge Runtime, так и при обычной серверной генерации.

## twitter-image

Файлы `twitter-image.tsx` и `twitter-image.png` работают идентично своим og-аналогам, но генерируют теги для Twitter Cards:

```html
<meta name="twitter:image" content="..." />
<meta name="twitter:image:width" content="1200" />
<meta name="twitter:image:height" content="630" />
```

Тип карточки (`summary` или `summary_large_image`) задаётся отдельно через объект `metadata` в `layout.tsx` или `page.tsx`:

```tsx
// app/layout.tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  twitter: {
    card: 'summary_large_image',
    site: '@purpleschool',
  },
}
```

Если файл `twitter-image` не задан, Twitter автоматически использует `opengraph-image` как запасной вариант. Поэтому в большинстве проектов достаточно одного `opengraph-image`.

Создавать отдельный `twitter-image` имеет смысл, если:
- Нужен другой кроп или соотношение сторон
- Дизайн Twitter-превью отличается от общего og-изображения
- Используется карточка `summary` (квадратная, 1:1) вместо `summary_large_image`

## Иерархия и наследование

Next.js использует ближайший найденный файл вверх по дереву маршрутов. Это значит:

```
app/
  opengraph-image.png        ← используется для всех маршрутов
  blog/
    opengraph-image.tsx      ← переопределяет для /blog и всех вложенных
    [slug]/
      opengraph-image.tsx    ← переопределяет только для /blog/:slug
```

При такой структуре:
- `/` — использует `app/opengraph-image.png`
- `/about` — использует `app/opengraph-image.png`
- `/blog` — использует `app/blog/opengraph-image.tsx`
- `/blog/my-post` — использует `app/blog/[slug]/opengraph-image.tsx`

## Генерация нескольких изображений

Иногда нужно вернуть несколько вариантов og-изображений — например, в разных языках или размерах. Для этого функция должна возвращать массив объектов с данными:

```tsx
// app/blog/[slug]/opengraph-image.tsx
import { ImageResponse } from 'next/og'

export async function generateImageMetadata() {
  return [
    {
      contentType: 'image/png',
      size: { width: 1200, height: 630 },
      id: 'og',
    },
    {
      contentType: 'image/png',
      size: { width: 800, height: 800 },
      id: 'square',
    },
  ]
}

interface Props {
  params: Promise<{ slug: string }>
  id: string
}

export default async function Image({ params, id }: Props) {
  const { slug } = await params

  const isSquare = id === 'square'

  return new ImageResponse(
    (
      <div
        style={{
          width: '100%',
          height: '100%',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
          background: '#1e1b4b',
          color: 'white',
          fontSize: isSquare ? 36 : 48,
        }}
      >
        {slug}
      </div>
    )
  )
}
```

Функция `generateImageMetadata` возвращает массив метаданных, а основная функция получает `id` для определения, какой вариант рендерить.

## Ограничения ImageResponse

Генератор изображений основан на библиотеке Satori, которая преобразует JSX в SVG, а затем в PNG. Из этого вытекает ряд ограничений:

**Поддерживаемые CSS-свойства** — только часть стандарта. Работают: `flexbox`, базовые свойства текста, `border`, `border-radius`, `background`, `opacity`, `transform`. Не работают: `grid`, `float`, сложные CSS-переменные, `:hover` и другие псевдоклассы.

**Только инлайн-стили** — объект `style` обязателен, классы CSS не применяются.

**Внешние изображения** — можно использовать через `fetch` или `img`-тег с абсолютным URL, но нужно учитывать время запроса.

**Размер бандла** — `ImageResponse` включает движок рендеринга, поэтому рекомендуется `runtime = 'edge'` для минимального холодного старта.

## Проверка результата

После настройки og-изображений важно проверить корректность генерации:

**Прямой URL изображения** — Next.js создаёт роут для изображения по пути `/<route>/opengraph-image`. Например, для `app/blog/[slug]/opengraph-image.tsx` изображение доступно по адресу `/blog/my-post/opengraph-image`.

**Инструменты для проверки:**
- [Open Graph Debugger от Facebook](https://developers.facebook.com/tools/debug/) — показывает, как Facebook видит страницу
- [Card Validator от Twitter](https://cards-dev.twitter.com/validator) — проверка Twitter Cards
- [opengraph.xyz](https://www.opengraph.xyz/) — универсальный превьюер

Проверить сгенерированные мета-теги можно также через инструменты разработчика браузера во вкладке Elements, найдя теги `og:image` в секции `<head>`.

## Пример полной настройки

Рассмотрим законченный пример для приложения с блогом:

```tsx
// app/opengraph-image.tsx — глобальное изображение
import { ImageResponse } from 'next/og'

export const runtime = 'edge'
export const size = { width: 1200, height: 630 }
export const contentType = 'image/png'
export const alt = 'Мой блог'

export default function Image() {
  return new ImageResponse(
    (
      <div
        style={{
          background: '#09090b',
          width: '100%',
          height: '100%',
          display: 'flex',
          flexDirection: 'column',
          alignItems: 'center',
          justifyContent: 'center',
          gap: 20,
        }}
      >
        <div style={{ fontSize: 72, fontWeight: 800, color: '#a78bfa' }}>
          Мой блог
        </div>
        <div style={{ fontSize: 28, color: '#71717a' }}>
          Статьи о веб-разработке
        </div>
      </div>
    ),
    { ...size }
  )
}
```

```tsx
// app/blog/[slug]/opengraph-image.tsx — изображение для статьи
import { ImageResponse } from 'next/og'
import { getPost } from '@/lib/api'

export const runtime = 'edge'
export const size = { width: 1200, height: 630 }
export const contentType = 'image/png'

interface Props {
  params: Promise<{ slug: string }>
}

export async function generateAlt({ params }: Props) {
  const { slug } = await params
  const post = await getPost(slug)
  return post.title
}

export default async function Image({ params }: Props) {
  const { slug } = await params
  const post = await getPost(slug)

  return new ImageResponse(
    (
      <div
        style={{
          background: '#09090b',
          width: '100%',
          height: '100%',
          display: 'flex',
          flexDirection: 'column',
          padding: '80px',
          justifyContent: 'space-between',
        }}
      >
        <div style={{ fontSize: 20, color: '#a78bfa', fontWeight: 600 }}>
          Мой блог
        </div>
        <div
          style={{
            fontSize: 58,
            fontWeight: 700,
            color: '#fafafa',
            lineHeight: 1.15,
          }}
        >
          {post.title}
        </div>
        <div style={{ fontSize: 22, color: '#52525b' }}>
          {post.publishedAt} · {post.author}
        </div>
      </div>
    ),
    { ...size }
  )
}
```

```tsx
// app/layout.tsx — базовые настройки Twitter Cards
import type { Metadata } from 'next'

export const metadata: Metadata = {
  twitter: {
    card: 'summary_large_image',
  },
}
```

Такая структура обеспечивает:
- Единое брендированное изображение для главной страницы и всех разделов без собственных og-файлов
- Уникальное изображение с заголовком для каждой статьи блога
- Корректный тип Twitter Card на всех страницах

Чтобы глубже разобраться с Next.js App Router, метаданными и оптимизацией — [курс по Next.js на PurpleSchool](https://purpleschool.ru/course/nextjs?utm_source=knowledgebase&utm_medium=text&utm_campaign=opengraph-image-twitter-image).