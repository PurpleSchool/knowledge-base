---
metaTitle: "React Suspense для загрузки данных — полное руководство"
metaDescription: "Как использовать React Suspense для загрузки данных: use(), Suspense boundaries, интеграция с библиотеками и обработка ошибок через ErrorBoundary."
author: "Антон Ларичев"
title: "React Suspense для загрузки данных"
preview: "Разбираем React Suspense для асинхронной загрузки данных: границы ожидания, хук use(), ErrorBoundary и интеграция с популярными библиотеками."
---

## React Suspense для загрузки данных

React Suspense — механизм декларативного управления асинхронными операциями. Вместо того чтобы вручную отслеживать состояния `loading`, `error` и `data` в каждом компоненте, вы делегируете отображение загрузки ближайшему `<Suspense>`-компоненту в дереве.

Начиная с React 18, Suspense официально поддерживается для загрузки данных совместно с новым хуком `use()` и серверными компонентами. Это меняет подход к написанию асинхронного кода в React-приложениях.

## Как работает Suspense

Когда компонент не готов отрендериться (например, ожидает данные), он «приостанавливается» — бросает специальный промис. React перехватывает этот сигнал и отображает `fallback` из ближайшего родительского `<Suspense>`. Когда промис разрешается, React повторно рендерит компонент с готовыми данными.

```tsx
import { Suspense } from 'react';
import { UserProfile } from './UserProfile';

function App() {
  return (
    <Suspense fallback={<p>Загрузка профиля...</p>}>
      <UserProfile userId={42} />
    </Suspense>
  );
}
```

Здесь `<UserProfile>` может приостановиться во время загрузки данных пользователя. Пока это происходит, пользователь видит `<p>Загрузка профиля...</p>`.

## Хук use() для работы с промисами

В React 19 появился хук `use()`, который позволяет «разворачивать» промисы прямо внутри компонентов. В отличие от `await`, он может вызываться внутри условных конструкций и циклов.

```tsx
import { use, Suspense } from 'react';

interface User {
  id: number;
  name: string;
  email: string;
}

async function fetchUser(id: number): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) {
    throw new Error('Пользователь не найден');
  }
  return response.json();
}

function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise);

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}

function App() {
  const userPromise = fetchUser(42);

  return (
    <Suspense fallback={<p>Загрузка...</p>}>
      <UserProfile userPromise={userPromise} />
    </Suspense>
  );
}
```

Важный момент: промис нужно создавать вне компонента или кешировать, иначе при каждом рендере будет создаваться новый запрос.

## Серверные компоненты и Suspense

В Next.js App Router серверные компоненты могут быть асинхронными. Suspense здесь работает особенно элегантно — серверный компонент просто использует `async/await`.

```tsx
// app/users/[id]/page.tsx
import { Suspense } from 'react';

async function UserDetails({ id }: { id: string }) {
  const response = await fetch(`https://api.example.com/users/${id}`);
  const user = await response.json();

  return (
    <article>
      <h1>{user.name}</h1>
      <p>Email: {user.email}</p>
      <p>Роль: {user.role}</p>
    </article>
  );
}

async function UserPosts({ userId }: { userId: string }) {
  const response = await fetch(`https://api.example.com/users/${userId}/posts`);
  const posts = await response.json();

  return (
    <ul>
      {posts.map((post: { id: number; title: string }) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}

export default function UserPage({ params }: { params: { id: string } }) {
  return (
    <div>
      <Suspense fallback={<p>Загрузка данных пользователя...</p>}>
        <UserDetails id={params.id} />
      </Suspense>

      <Suspense fallback={<p>Загрузка публикаций...</p>}>
        <UserPosts userId={params.id} />
      </Suspense>
    </div>
  );
}
```

Здесь `<UserDetails>` и `<UserPosts>` загружаются параллельно и независимо. Каждый компонент показывает свой fallback, пока ожидает данные.

## Обработка ошибок через ErrorBoundary

Suspense обрабатывает состояние загрузки, но не ошибки. Для перехвата ошибок используется `ErrorBoundary` — компонент-класс, который перехватывает исключения в дочернем дереве.

```tsx
import { Component, ReactNode } from 'react';

interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
}

class ErrorBoundary extends Component<
  { children: ReactNode; fallback: ReactNode },
  ErrorBoundaryState
> {
  constructor(props: { children: ReactNode; fallback: ReactNode }) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback;
    }
    return this.props.children;
  }
}
```

Комбинируйте `ErrorBoundary` и `Suspense` для полного покрытия асинхронных сценариев:

```tsx
function UserSection({ userId }: { userId: number }) {
  return (
    <ErrorBoundary
      fallback={<p>Ошибка при загрузке пользователя. Попробуйте позже.</p>}
    >
      <Suspense fallback={<p>Загрузка...</p>}>
        <UserProfile userId={userId} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

`ErrorBoundary` оборачивает `Suspense`, а не наоборот — тогда ошибки из асинхронных компонентов будут перехвачены корректно.

## Вложенные границы Suspense

Можно создавать несколько уровней `Suspense` для детального контроля над UX. Более глубокие границы перехватывают приостановки раньше, чем внешние.

```tsx
function Dashboard() {
  return (
    <Suspense fallback={<DashboardSkeleton />}>
      <DashboardHeader />

      <div className="grid">
        <Suspense fallback={<StatsSkeleton />}>
          <StatsWidget />
        </Suspense>

        <Suspense fallback={<ChartSkeleton />}>
          <RevenueChart />
        </Suspense>

        <Suspense fallback={<TableSkeleton />}>
          <RecentOrdersTable />
        </Suspense>
      </div>
    </Suspense>
  );
}
```

Каждый виджет загружается независимо. Если `<RevenueChart>` загружается медленно, остальные виджеты появятся раньше, не ожидая его.

## Интеграция с TanStack Query

TanStack Query (React Query) поддерживает Suspense через опцию `suspense` или специальные хуки.

```tsx
import { useSuspenseQuery } from '@tanstack/react-query';

interface Product {
  id: number;
  name: string;
  price: number;
}

function ProductCard({ productId }: { productId: number }) {
  const { data: product } = useSuspenseQuery<Product>({
    queryKey: ['product', productId],
    queryFn: async () => {
      const res = await fetch(`/api/products/${productId}`);
      return res.json();
    },
  });

  return (
    <div className="card">
      <h3>{product.name}</h3>
      <p>{product.price} ₽</p>
    </div>
  );
}

function ProductList({ ids }: { ids: number[] }) {
  return (
    <ErrorBoundary fallback={<p>Не удалось загрузить товары</p>}>
      <Suspense fallback={<p>Загрузка товаров...</p>}>
        <div className="grid">
          {ids.map((id) => (
            <ProductCard key={id} productId={id} />
          ))}
        </div>
      </Suspense>
    </ErrorBoundary>
  );
}
```

`useSuspenseQuery` гарантирует, что `data` всегда определена — не нужно проверять `isLoading` или делать ненужные проверки типов.

## Паттерн «начать загрузку как можно раньше»

Частая ошибка — создавать промис внутри компонента, который его использует. Это приводит к «водопаду» запросов (waterfall): сначала рендерится родитель, потом начинается запрос дочернего компонента.

Правильный подход — инициировать загрузку как можно выше в дереве:

```tsx
// Плохо: запрос начинается только когда рендерится UserProfile
function ParentComponent() {
  return (
    <Suspense fallback={<p>Загрузка...</p>}>
      <UserProfile userId={42} />
    </Suspense>
  );
}

function UserProfile({ userId }: { userId: number }) {
  // Промис создаётся здесь — поздно!
  const user = use(fetchUser(userId));
  return <div>{user.name}</div>;
}
```

```tsx
// Хорошо: запрос инициируется в родителе
function ParentComponent() {
  // Промис создаётся до рендера дочернего компонента
  const userPromise = fetchUser(42);

  return (
    <Suspense fallback={<p>Загрузка...</p>}>
      <UserProfile userPromise={userPromise} />
    </Suspense>
  );
}

function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise);
  return <div>{user.name}</div>;
}
```

Во втором случае запрос начинается немедленно при рендере родителя, параллельно с инициализацией дочернего компонента.

## useTransition и отложенные обновления

При навигации или смене фильтров можно использовать `useTransition`, чтобы старый контент оставался видимым, пока загружается новый.

```tsx
import { useState, useTransition, Suspense } from 'react';

function SearchPage() {
  const [query, setQuery] = useState('');
  const [debouncedQuery, setDebouncedQuery] = useState('');
  const [isPending, startTransition] = useTransition();

  function handleSearch(value: string) {
    setQuery(value);
    startTransition(() => {
      setDebouncedQuery(value);
    });
  }

  return (
    <div>
      <input
        value={query}
        onChange={(e) => handleSearch(e.target.value)}
        placeholder="Поиск..."
      />

      <div style={{ opacity: isPending ? 0.5 : 1 }}>
        <Suspense fallback={<p>Поиск...</p>}>
          <SearchResults query={debouncedQuery} />
        </Suspense>
      </div>
    </div>
  );
}
```

С `useTransition` React не сразу переключается на новый fallback — он сначала пытается показать новый контент, а старые результаты остаются видимыми (с пониженной непрозрачностью в примере выше) до тех пор, пока не появятся новые данные.

## Скелетоны как fallback

Вместо простого текста в `fallback` используйте скелетоны — плейсхолдеры, повторяющие структуру будущего контента. Это снижает воспринимаемое время ожидания.

```tsx
function UserCardSkeleton() {
  return (
    <div className="card skeleton">
      <div className="skeleton-avatar" />
      <div className="skeleton-line" style={{ width: '60%' }} />
      <div className="skeleton-line" style={{ width: '40%' }} />
    </div>
  );
}

function UserListSkeleton() {
  return (
    <div className="user-list">
      {Array.from({ length: 5 }).map((_, i) => (
        <UserCardSkeleton key={i} />
      ))}
    </div>
  );
}

function UserListPage() {
  return (
    <Suspense fallback={<UserListSkeleton />}>
      <UserList />
    </Suspense>
  );
}
```

Скелетоны требуют CSS-анимации пульсации, но их реализация зависит от UI-библиотеки проекта.

## Типичные ошибки

**Создание промиса внутри компонента без кеширования.** При каждом рендере создаётся новый промис, что приводит к бесконечному циклу обновлений.

```tsx
// Ошибка: промис пересоздаётся на каждый рендер
function BadComponent() {
  const data = use(fetch('/api/data').then(r => r.json()));
  return <div>{data.value}</div>;
}

// Правильно: промис создаётся вне компонента или кешируется
const dataPromise = fetch('/api/data').then(r => r.json());

function GoodComponent() {
  const data = use(dataPromise);
  return <div>{data.value}</div>;
}
```

**Отсутствие ErrorBoundary.** Если промис отклоняется, а `ErrorBoundary` нет, ошибка «всплывёт» до корня приложения.

**Слишком широкая граница Suspense.** Если одна граница покрывает весь экран, пользователь не видит частично загруженный контент. Разбивайте на несколько независимых границ.

## Итог

React Suspense делает асинхронный код декларативным: компонент описывает только «счастливый путь», а состояния загрузки и ошибок управляются границами. Ключевые принципы:

- Используйте `use()` для разворачивания промисов в клиентских компонентах
- Оборачивайте каждую `<Suspense>` в `<ErrorBoundary>` для полного покрытия
- Инициируйте загрузку данных как можно выше в дереве компонентов
- Создавайте несколько независимых границ вместо одной глобальной
- Применяйте `useTransition` для плавных переходов без мерцания fallback

Для углублённого изучения React и современных паттернов загрузки данных — [курс по React на PurpleSchool](https://purpleschool.ru/course/react?utm_source=knowledgebase&utm_medium=text&utm_campaign=react-suspense-data-fetching).
