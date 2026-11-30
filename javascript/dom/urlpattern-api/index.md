---
metaTitle: "URLPattern API в JavaScript — сопоставление URL с шаблонами"
metaDescription: "URLPattern API — встроенный браузерный инструмент для сопоставления URL с шаблонами. Маршрутизация, Service Workers, валидация URL с примерами кода."
author: "Антон Ларичев"
title: "URLPattern API в JavaScript"
preview: "URLPattern API — нативный способ сопоставлять URL с шаблонами без сторонних библиотек. Разбираем синтаксис, именованные группы и практические сценарии применения."
---

## Что такое URLPattern API

URLPattern API — это встроенный браузерный интерфейс для сопоставления URL-адресов с заданными шаблонами. До его появления разработчики использовали сторонние библиотеки вроде `path-to-regexp` или `minimatch`, либо писали сложные регулярные выражения вручную. URLPattern стандартизирует этот подход и делает его доступным нативно.

API особенно полезен в трёх ситуациях:

- маршрутизация в Service Workers
- валидация и разбор входящих URL
- реализация клиентского роутинга без фреймворков

Спецификация принята группой WHATWG и поддерживается в Chrome/Edge начиная с версии 95, в Node.js — начиная с 18.17 (через флаг `--experimental-global-customevent`, а полноценно — с 19). Safari добавил поддержку в версии 17.4.

## Создание экземпляра URLPattern

Конструктор принимает либо строку-шаблон, либо объект с отдельными компонентами URL.

```javascript
// Строковый шаблон
const pattern = new URLPattern('https://example.com/users/:id');

// Объект с компонентами
const pattern2 = new URLPattern({
  protocol: 'https',
  hostname: 'example.com',
  pathname: '/users/:id'
});
```

Если передать относительный путь, нужно указать базовый URL вторым аргументом:

```javascript
const pattern = new URLPattern('/products/:slug', 'https://shop.example.com');
```

## Основные методы: test() и exec()

URLPattern предоставляет два метода для работы с URL.

### test()

Возвращает `true` или `false` — подходит ли URL под шаблон:

```javascript
const pattern = new URLPattern('https://example.com/blog/:year/:slug');

console.log(pattern.test('https://example.com/blog/2024/my-article')); // true
console.log(pattern.test('https://example.com/shop/item'));            // false
console.log(pattern.test('http://example.com/blog/2024/post'));        // false (протокол отличается)
```

### exec()

Возвращает объект с результатами сопоставления или `null`, если URL не подошёл. Результат содержит захваченные группы по каждому компоненту URL:

```javascript
const pattern = new URLPattern('https://example.com/blog/:year/:slug');
const result = pattern.exec('https://example.com/blog/2024/urlpattern-api');

console.log(result);
// {
//   inputs: ['https://example.com/blog/2024/urlpattern-api'],
//   protocol: { input: 'https', groups: {} },
//   hostname: { input: 'example.com', groups: {} },
//   pathname: {
//     input: '/blog/2024/urlpattern-api',
//     groups: { year: '2024', slug: 'urlpattern-api' }
//   },
//   search: { input: '', groups: {} },
//   hash: { input: '', groups: {} },
//   ...
// }

const { year, slug } = result.pathname.groups;
console.log(year);  // '2024'
console.log(slug);  // 'urlpattern-api'
```

## Синтаксис шаблонов

URLPattern использует синтаксис, схожий с популярными роутерами (Express, React Router), но с дополнительными возможностями.

### Именованные группы

Двоеточие перед именем создаёт именованную группу, которая захватывает один сегмент пути:

```javascript
const pattern = new URLPattern('/api/:version/users/:userId', 'https://api.example.com');
const result = pattern.exec('https://api.example.com/api/v2/users/42');

console.log(result.pathname.groups.version); // 'v2'
console.log(result.pathname.groups.userId);  // '42'
```

### Символ подстановки *

Звёздочка соответствует любой последовательности символов, включая слэши:

```javascript
const pattern = new URLPattern('/files/*', 'https://cdn.example.com');

console.log(pattern.test('https://cdn.example.com/files/images/photo.jpg')); // true
console.log(pattern.test('https://cdn.example.com/files/docs/report.pdf'));  // true
```

Для захвата значения подстановки используйте именованную группу со звёздочкой:

```javascript
const pattern = new URLPattern('/files/:path*', 'https://cdn.example.com');
const result = pattern.exec('https://cdn.example.com/files/2024/january/photo.jpg');

console.log(result.pathname.groups.path); // '2024/january/photo.jpg'
```

### Необязательные сегменты

Знак вопроса делает предыдущий токен необязательным:

```javascript
const pattern = new URLPattern('/shop/:category?/:product', 'https://example.com');

console.log(pattern.test('https://example.com/shop/electronics/phone')); // true
console.log(pattern.test('https://example.com/shop/phone'));              // true
```

### Встроенные регулярные выражения

Внутри фигурных скобок или после именованной группы можно указать регулярное выражение для уточнения шаблона:

```javascript
// Только числовые id
const pattern = new URLPattern('/users/:id(\\d+)', 'https://example.com');

console.log(pattern.test('https://example.com/users/123'));  // true
console.log(pattern.test('https://example.com/users/abc'));  // false
```

## Сопоставление по компонентам URL

URLPattern позволяет задать шаблон отдельно для каждого компонента: протокола, хоста, пути, строки запроса и хэша.

```javascript
const pattern = new URLPattern({
  protocol: 'https',
  hostname: ':subdomain.example.com',
  pathname: '/dashboard',
  search: '?tab=:tab'
});

const result = pattern.exec('https://admin.example.com/dashboard?tab=users');

if (result) {
  console.log(result.hostname.groups.subdomain); // 'admin'
  console.log(result.search.groups.tab);         // 'users'
}
```

### Шаблоны для hostname

Именованные группы в hostname работают на уровне поддоменов:

```javascript
const pattern = new URLPattern({
  hostname: ':tenant.saas-app.com',
  pathname: '/*'
});

const result = pattern.exec('https://acme-corp.saas-app.com/settings');
console.log(result?.hostname.groups.tenant); // 'acme-corp'
```

## Практические примеры

### Маршрутизация в Service Worker

Service Workers часто перехватывают сетевые запросы и возвращают кэшированные ответы. URLPattern идеально подходит для определения, какие запросы обрабатывать:

```javascript
// sw.js
const routes = [
  {
    pattern: new URLPattern({ pathname: '/api/users/:id' }),
    handler: handleUserRequest
  },
  {
    pattern: new URLPattern({ pathname: '/api/posts/:slug' }),
    handler: handlePostRequest
  },
  {
    pattern: new URLPattern({ pathname: '/static/*' }),
    handler: handleStaticAsset
  }
];

self.addEventListener('fetch', (event) => {
  const { request } = event;

  for (const route of routes) {
    const match = route.pattern.exec(request.url);
    if (match) {
      event.respondWith(route.handler(request, match));
      return;
    }
  }
});

async function handleUserRequest(request, match) {
  const userId = match.pathname.groups.id;
  const cached = await caches.match(`/api/users/${userId}`);
  return cached ?? fetch(request);
}
```

### Простой клиентский роутер

```javascript
class Router {
  #routes = [];

  add(pattern, handler) {
    this.#routes.push({
      pattern: new URLPattern(pattern, window.location.origin),
      handler
    });
    return this;
  }

  navigate(url) {
    for (const route of this.#routes) {
      const match = route.pattern.exec(url);
      if (match) {
        route.handler(match);
        return;
      }
    }
    console.warn('No route matched:', url);
  }
}

const router = new Router();

router
  .add('/', () => renderHome())
  .add('/users/:id', (match) => renderUser(match.pathname.groups.id))
  .add('/posts/:year/:slug', (match) => {
    const { year, slug } = match.pathname.groups;
    renderPost(year, slug);
  });

// Навигация
window.addEventListener('popstate', () => {
  router.navigate(window.location.href);
});

document.addEventListener('click', (event) => {
  const link = event.target.closest('a[href]');
  if (!link) return;

  const url = new URL(link.href);
  if (url.origin === window.location.origin) {
    event.preventDefault();
    history.pushState(null, '', url);
    router.navigate(url.href);
  }
});
```

### Валидация URL по формату

```javascript
function validateApiUrl(url) {
  const validPatterns = [
    new URLPattern('https://api.example.com/v:version(\\d+)/*'),
    new URLPattern('https://staging-api.example.com/*')
  ];

  return validPatterns.some(pattern => pattern.test(url));
}

console.log(validateApiUrl('https://api.example.com/v2/users'));         // true
console.log(validateApiUrl('https://api.example.com/v3/orders/123'));    // true
console.log(validateApiUrl('https://api.example.com/beta/users'));       // false
console.log(validateApiUrl('https://staging-api.example.com/health'));   // true
console.log(validateApiUrl('http://api.example.com/v1/users'));           // false (HTTP)
```

### Извлечение параметров из текущего URL

```javascript
function getRouteParams() {
  const pattern = new URLPattern('/products/:category/:productId', window.location.origin);
  const result = pattern.exec(window.location.href);

  if (!result) return null;

  return {
    category: result.pathname.groups.category,
    productId: result.pathname.groups.productId
  };
}

// URL: https://shop.example.com/products/electronics/laptop-pro-15
const params = getRouteParams();
console.log(params); // { category: 'electronics', productId: 'laptop-pro-15' }
```

## Поддержка в браузерах и полифилл

По состоянию на конец 2024 года URLPattern поддерживается в:

- Chrome / Edge: 95+
- Safari: 17.4+
- Firefox: не поддерживается нативно (но есть полифилл)
- Node.js: 19+ (нативно), 18.17+ (через флаг)

Для проектов, которым нужна поддержка Firefox или старых браузеров, существует официальный полифилл от разработчиков стандарта:

```bash
npm install urlpattern-polyfill
```

```javascript
import 'urlpattern-polyfill';

// Теперь URLPattern доступен глобально
const pattern = new URLPattern('/api/:resource', 'https://example.com');
```

Проверка поддержки перед использованием:

```javascript
if ('URLPattern' in globalThis) {
  // Нативная поддержка
  const pattern = new URLPattern('/users/:id', 'https://example.com');
} else {
  // Загрузить полифилл динамически
  const { URLPattern } = await import('urlpattern-polyfill');
}
```

## Сравнение с регулярными выражениями

Тот же функционал на чистых регулярных выражениях требует значительно больше кода:

```javascript
// С URLPattern
const pattern = new URLPattern('https://example.com/users/:id/posts/:postId');
const result = pattern.exec('https://example.com/users/42/posts/100');
const { id, postId } = result.pathname.groups;

// Аналог на регулярных выражениях
const regex = /^https:\/\/example\.com\/users\/([^\/]+)\/posts\/([^\/]+)$/;
const match = 'https://example.com/users/42/posts/100'.match(regex);
const [, id2, postId2] = match ?? [];
```

URLPattern не только короче — он автоматически учитывает кодирование URL, нормализацию пути и особенности разбора каждого компонента. Регулярные выражения вручную легко сделать некорректными при работе с query string или fragment.

## Итоги

URLPattern API решает распространённую задачу сопоставления URL без подключения сторонних зависимостей. Его ключевые преимущества:

- читаемый синтаксис именованных групп
- раздельная работа с каждым компонентом URL
- поддержка регулярных выражений внутри шаблонов
- нативная интеграция с браузерными API, особенно Service Workers

Для проектов на Node.js стоит дождаться стабильной поддержки или использовать полифилл. В браузерных проектах с актуальными версиями Chromium и Safari URLPattern уже готов к продакшн-использованию.

Чтобы углубиться в работу с браузерными API и современным JavaScript, посмотрите курс на PurpleSchool: https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=urlpattern-api
