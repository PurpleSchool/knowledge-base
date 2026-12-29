---
metaTitle: "Prop Drilling в React: способы решения проблемы"
metaDescription: "Как избавиться от prop drilling в React: Context API, декомпозиция компонентов и Zustand с примерами кода."
author: "Антон Ларичев"
title: "React: решение проблемы prop drilling"
preview: "Разбираем проблему prop drilling, её последствия и три практических способа решения: Context API, композиция компонентов и внешние библиотеки состояния."
---

## Что такое prop drilling

Prop drilling — ситуация, когда данные передаются через несколько промежуточных компонентов только ради того, чтобы добраться до глубоко вложенного потомка. Промежуточные компоненты при этом сами данные не используют, а лишь «пробрасывают» их дальше.

Представьте дерево компонентов:

```
App
└── Layout
    └── Sidebar
        └── UserMenu
            └── Avatar  ← нужен user
```

Если `user` живёт в `App`, то без специальных инструментов его придётся передавать через `Layout`, `Sidebar` и `UserMenu` — хотя ни один из них в `user` не заинтересован.

```tsx
// App.tsx
function App() {
  const user = { name: 'Антон', avatar: '/avatar.png' };
  return <Layout user={user} />;
}

// Layout.tsx — user здесь не нужен, но приходится принимать и передавать
function Layout({ user }: { user: User }) {
  return <Sidebar user={user} />;
}

// Sidebar.tsx — то же самое
function Sidebar({ user }: { user: User }) {
  return <UserMenu user={user} />;
}

// UserMenu.tsx — и снова
function UserMenu({ user }: { user: User }) {
  return <Avatar user={user} />;
}

// Avatar.tsx — наконец-то использует
function Avatar({ user }: { user: User }) {
  return <img src={user.avatar} alt={user.name} />;
}
```

## Почему это проблема

Проброс пропсов через несколько уровней приводит к нескольким неприятным последствиям.

**Лишняя связанность.** `Layout`, `Sidebar` и `UserMenu` знают о существовании `user`, хотя в их логике этот объект никак не участвует. Любое изменение структуры `User` заставляет трогать все эти компоненты.

**Сложный рефакторинг.** Если потребуется переименовать проп или изменить его тип, придётся пройтись по всей цепочке.

**Низкая читаемость.** Разработчик, открыв `Sidebar`, видит проп `user` и вынужден гадать — он здесь используется или просто проходит мимо?

**Переиспользование затруднено.** Вставить `Sidebar` в другое место без передачи `user` не получится, даже если в новом контексте этого компонента `user` не нужен.

## Решение 1: React Context API

Context API — встроенный в React механизм для распространения данных вниз по дереву без явной передачи пропсов.

### Создание контекста

```tsx
// context/UserContext.tsx
import { createContext, useContext, ReactNode } from 'react';

interface User {
  name: string;
  avatar: string;
}

interface UserContextValue {
  user: User | null;
}

const UserContext = createContext<UserContextValue | null>(null);

export function UserProvider({ user, children }: { user: User; children: ReactNode }) {
  return (
    <UserContext.Provider value={{ user }}>
      {children}
    </UserContext.Provider>
  );
}

export function useUser(): UserContextValue {
  const ctx = useContext(UserContext);
  if (!ctx) throw new Error('useUser must be used within UserProvider');
  return ctx;
}
```

### Оборачиваем дерево в Provider

```tsx
// App.tsx
import { UserProvider } from './context/UserContext';

function App() {
  const user = { name: 'Антон', avatar: '/avatar.png' };
  return (
    <UserProvider user={user}>
      <Layout />
    </UserProvider>
  );
}
```

### Промежуточные компоненты больше не знают о user

```tsx
// Layout.tsx
function Layout() {
  return <Sidebar />;
}

// Sidebar.tsx
function Sidebar() {
  return <UserMenu />;
}

// UserMenu.tsx
function UserMenu() {
  return <Avatar />;
}
```

### Потребитель читает данные напрямую

```tsx
// Avatar.tsx
import { useUser } from '../context/UserContext';

function Avatar() {
  const { user } = useUser();
  if (!user) return null;
  return <img src={user.avatar} alt={user.name} />;
}
```

Теперь цепочка пропсов исчезла полностью. Каждый компонент работает только с теми данными, которые ему действительно нужны.

### Контекст с обновлением состояния

Часто контекст хранит не только данные, но и функции их изменения.

```tsx
// context/ThemeContext.tsx
import { createContext, useContext, useState, ReactNode } from 'react';

type Theme = 'light' | 'dark';

interface ThemeContextValue {
  theme: Theme;
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>('light');

  const toggleTheme = () => {
    setTheme(prev => (prev === 'light' ? 'dark' : 'light'));
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme(): ThemeContextValue {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used within ThemeProvider');
  return ctx;
}
```

Использование в компоненте:

```tsx
import { useTheme } from '../context/ThemeContext';

function ThemeToggle() {
  const { theme, toggleTheme } = useTheme();
  return (
    <button onClick={toggleTheme}>
      Текущая тема: {theme}
    </button>
  );
}
```

### Когда стоит осторожно использовать Context

Context не бесплатен с точки зрения производительности. При изменении значения контекста **все** компоненты-потребители перерисовываются. Поэтому:

- Не помещайте в один контекст данные, которые меняются с разной частотой.
- Разделяйте часто меняющиеся данные (например, текущий курс валюты) и редко меняющиеся (например, профиль пользователя) на разные контексты.
- Мемоизируйте значение контекста с помощью `useMemo`, если объект пересоздаётся на каждый рендер.

```tsx
import { useMemo } from 'react';

export function UserProvider({ user, children }: { user: User; children: ReactNode }) {
  const value = useMemo(() => ({ user }), [user]);
  return (
    <UserContext.Provider value={value}>
      {children}
    </UserContext.Provider>
  );
}
```

## Решение 2: Декомпозиция компонентов (Component Composition)

Ещё один мощный, но часто недооцениваемый способ — изменить структуру компонентов, передавая **готовые элементы** вместо данных.

Идея: вместо того чтобы передавать `user` вглубь, создаём `<Avatar />` наверху и передаём его как `children` или именованный слот.

```tsx
// App.tsx
function App() {
  const user = { name: 'Антон', avatar: '/avatar.png' };
  return (
    <Layout
      sidebar={
        <UserMenu>
          <Avatar user={user} />
        </UserMenu>
      }
    />
  );
}

// Layout.tsx — принимает готовый JSX, ничего не знает о user
function Layout({ sidebar }: { sidebar: ReactNode }) {
  return (
    <div className="layout">
      <aside>{sidebar}</aside>
      <main>Контент</main>
    </div>
  );
}

// UserMenu.tsx — принимает children, тоже не знает о user
function UserMenu({ children }: { children: ReactNode }) {
  return <nav className="user-menu">{children}</nav>;
}

// Avatar.tsx — получает user напрямую от App
function Avatar({ user }: { user: User }) {
  return <img src={user.avatar} alt={user.name} />;
}
```

Этот подход устраняет prop drilling без введения дополнительных абстракций (провайдеров, хуков). Он особенно хорош для компонентов-обёрток (`Modal`, `Card`, `Page`), которые по своей природе не должны знать, что именно они отображают внутри.

### Именованные слоты

Для более сложных случаев можно использовать несколько именованных prop-ов с JSX:

```tsx
interface DashboardProps {
  header: ReactNode;
  sidebar: ReactNode;
  content: ReactNode;
  footer: ReactNode;
}

function Dashboard({ header, sidebar, content, footer }: DashboardProps) {
  return (
    <div className="dashboard">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{content}</main>
      <footer>{footer}</footer>
    </div>
  );
}

// Использование в App — данные не пробрасываются, они рядом
function App() {
  const user = { name: 'Антон', avatar: '/avatar.png' };
  const stats = useStats();

  return (
    <Dashboard
      header={<Navbar user={user} />}
      sidebar={<SidebarMenu user={user} />}
      content={<StatsPanel stats={stats} />}
      footer={<Footer />}
    />
  );
}
```

## Решение 3: Zustand — внешнее управление состоянием

Когда приложение достаточно большое и контекст начинает порождать большое количество провайдеров или проблемы с производительностью, стоит рассмотреть внешние библиотеки управления состоянием. Zustand — одна из наиболее лаконичных.

### Установка

```bash
npm install zustand
```

### Создание стора

```ts
// store/userStore.ts
import { create } from 'zustand';

interface User {
  name: string;
  avatar: string;
}

interface UserStore {
  user: User | null;
  setUser: (user: User) => void;
  clearUser: () => void;
}

export const useUserStore = create<UserStore>((set) => ({
  user: null,
  setUser: (user) => set({ user }),
  clearUser: () => set({ user: null }),
}));
```

### Запись данных

```tsx
// App.tsx
import { useUserStore } from './store/userStore';

function App() {
  const setUser = useUserStore((state) => state.setUser);

  useEffect(() => {
    // например, после загрузки профиля
    setUser({ name: 'Антон', avatar: '/avatar.png' });
  }, [setUser]);

  return <Layout />;
}
```

### Чтение данных в любом компоненте без пропсов

```tsx
// Avatar.tsx
import { useUserStore } from '../store/userStore';

function Avatar() {
  const user = useUserStore((state) => state.user);
  if (!user) return null;
  return <img src={user.avatar} alt={user.name} />;
}
```

Gлавное преимущество Zustand перед Context — гранулярные подписки. Компонент перерисовывается только при изменении той части стора, которую он читает через селектор.

```tsx
// Перерисовывается только при изменении user.avatar, не при изменении всего user
const avatar = useUserStore((state) => state.user?.avatar);
```

## Сравнение подходов

### Context API

- Встроен в React, не требует зависимостей.
- Хорошо работает для данных, которые меняются редко: тема, локаль, данные авторизованного пользователя.
- При частых обновлениях требует аккуратной мемоизации.

### Декомпозиция компонентов

- Нулевая стоимость: никаких зависимостей, никаких провайдеров.
- Лучший выбор для компонентов-лейаутов и обёрток.
- Не подходит, когда данные нужны в нескольких несвязанных ветках дерева одновременно.

### Zustand и другие библиотеки

- Оптимален для часто обновляемого глобального состояния.
- Гранулярные подписки — компонент перерисовывается только при необходимости.
- Добавляет зависимость в проект; оправданно при средних и крупных приложениях.

## Когда что применять

| Ситуация | Решение |
|---|---|
| Данные нужны в одной ветке дерева | Декомпозиция компонентов |
| Редко меняющиеся глобальные данные | Context API |
| Часто меняющиеся глобальные данные | Zustand / Redux Toolkit |
| Несколько несвязанных потребителей | Context API или Zustand |
| Компонент-лейаут или обёртка | Декомпозиция (children / слоты) |

Отдельного внимания заслуживает правило: **не бросайтесь решать prop drilling сразу**. Если пропс передаётся через один-два уровня, это нормально и читаемо. Усложнение структуры ради устранения двух строк кода создаёт больше проблем, чем решает.

## Итог

Prop drilling — не баг и не ошибка архитектуры сам по себе, а сигнал о том, что стоит пересмотреть, как данные распространяются в приложении. React предлагает несколько встроенных инструментов для решения этой задачи, и выбор между ними зависит от масштаба проблемы:

- Небольшое дерево с лейаут-компонентами — декомпозиция и `children`.
- Глобальные редко меняющиеся данные — Context API.
- Большое приложение с частыми обновлениями состояния — Zustand или Redux Toolkit.

Освоить эти паттерны вместе с практическими проектами можно на курсе по React от PurpleSchool: [https://purpleschool.ru/course/react?utm_source=knowledgebase&utm_medium=text&utm_campaign=prop-drilling](https://purpleschool.ru/course/react?utm_source=knowledgebase&utm_medium=text&utm_campaign=prop-drilling)