---
metaTitle: "Что такое Vite: установка, dev, build и отличие от Webpack"
metaDescription: "Vite — инструмент сборки фронтенда. Установка через npm create vite@latest, команды dev, build и preview, чем dev-сервер и сборка отличаются от Webpack."
author: Антон Ларичев
title: Что такое Vite и как его установить
preview: Что такое Vite, как создать проект командой npm create vite@latest и чем dev-сервер и сборка отличаются от Webpack.
---

## Что такое Vite

Vite (французское «быстрый», произносится «вит») — инструмент сборки фронтенда. Его автор — Эван Ю, создатель Vue. Задача Vite — быстро открывать проект в браузере во время разработки и собирать статические файлы к публикации.

На ноябрь 2026 актуальная стабильная линейка — Vite 8 (вышла в марте 2026; на момент текста — 8.4). У неё две разные фазы:

- **Dev-сервер.** Браузер получает исходные ES-модули. Vite преобразует только тот файл, который страница запросила, и обновляет его через HMR, без полной пересборки приложения на каждый запуск.
- **Продакшен-сборка.** Команда сборки пакует проект бандлером Rolldown. По умолчанию минификация идёт через Oxc. На выходе — статические файлы, которые отдаёт обычный хостинг.

Vite нужен и для ванильного JavaScript, и как основа шаблонов React, Vue, Svelte, Preact. Эта страница про сам инструмент. Связка с React разобрана отдельно, ссылка в конце.

Для Vite 8 нужен Node.js **20.19+** или **22.12+**. Часть шаблонов просит версию ещё новее: если пакетный менеджер ругается на `engines`, обновите Node.js. Проверка:

```bash
node -v
```

## Установка

Новый проект ставят официальным скаффолдом. Отдельно ставить пакет `create-vite` не нужно: `npm create` скачает его сам.

```bash
npm create vite@latest
```

Мастер спросит имя папки, фреймворк и вариант (JavaScript или TypeScript). То же самое без вопросов в терминале, на примере ванильного JavaScript. Для npm 7 и новее перед флагами шаблона нужен `--`, иначе флаги заберёт сам npm:

```bash
npm create vite@latest my-app -- --template vanilla
cd my-app
npm install
```

Другие менеджеры вызывают тот же скаффолд:

```bash
yarn create vite my-app --template vanilla
pnpm create vite my-app --template vanilla
bun create vite my-app --template vanilla
```

Имя `.` создаёт проект в текущей папке. Частые шаблоны: `vanilla`, `vanilla-ts`, `react`, `react-ts`, `vue`, `vue-ts`.

В уже существующую папку Vite ставят как dev-зависимость. Точкой входа остаётся `index.html` в корне, а не поле `entry` в конфиге:

```bash
npm install -D vite
```

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="ru">
  <head>
    <meta charset="UTF-8" />
    <title>Vite</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

```bash
npx vite
```

Сервер по умолчанию слушает http://localhost:5173. Если порт занят, Vite берёт следующий свободный.

## Команды dev, build и preview

В проекте из `npm create vite@latest` в `package.json` уже лежат три скрипта:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

Запуск разработки:

```bash
npm run dev
```

Это алиас к `vite` / `vite dev` / `vite serve`. Сервер держит HMR: правка модуля уходит в браузер без перезагрузки всей страницы. Порт меняется флагом или полем `server.port` в `vite.config.js`:

```bash
npm run dev -- --port 3000 --open
```

Сборка к публикации:

```bash
npm run build
```

`vite build` читает `index.html` как вход, кладёт результат в каталог `dist` (`build.outDir`) и раскладывает ассеты в `dist/assets`. Этот каталог и выкладывают на статику. `vite preview` продакшен-сервером не является: он только локально отдаёт уже собранный `dist`, чтобы проверить результат до деплоя.

```bash
npm run preview
```

Порт preview по умолчанию — **4173**, не 5173. Сначала нужен свежий `npm run build`: preview не компилирует исходники, а раздаёт то, что уже лежит в `dist`.

## Чем Vite отличается от Webpack

Оба инструмента собирают фронтенд в файлы для браузера. Различается момент, когда появляется бандл.

| | Vite 8 | Webpack 5 |
|---|---|---|
| Старт dev-сервера | Отдаёт ES-модули и трансформирует файл по запросу браузера | Собирает граф модулей в бандл до первого ответа |
| Обновление кода | HMR по цепочке ESM-модулей | Пересборка затронутой части бандла |
| Продакшен | Бандл через Rolldown, минификация Oxc по умолчанию | Свой компилятор, минификация обычно через Terser |
| Старт проекта | Шаблона и `vite.config.js` хватает для CSS, ассетов и TypeScript | Для того же набора нужны loader и plugin |
| Точка входа | `index.html` со `<script type="module">` | JS-entry в конфиге Webpack |

Webpack по-прежнему уместен там, где уже есть его конфиг, нестандартные loader-ы или сборка, которую нельзя перенести на ESM в разработке. Новый проект на современном фронтенде быстрее начинается с Vite: dev-сервер не ждёт полного бандла, а конфиг короче.

Общее у них одно: в продакшене браузер получает бандл, а не россыпь исходных модулей. «Быстрый Vite» относится к разработке и к времени сборки, а не к отмене бандла на проде.

## Vite вместе с React

Шаблон React, плагин `@vitejs/plugin-react` и файлы `src/main.jsx` / `src/App.jsx` вынесены на отдельную страницу: [Vite в React: как создать и запустить проект](https://purpleschool.ru/knowledge-base/react/integration/vite-js-react).

Команда того шаблона:

```bash
npm create vite@latest my-react-app -- --template react
```

Для Vue есть отдельное руководство: [Vite с Vue](https://purpleschool.ru/knowledge-base/vue/tools/vite).

## Частая ошибка

Флаги шаблона передают npm без `--`:

```bash
npm create vite@latest my-app --template vanilla
```

На npm 7+ `--template` не доходит до create-vite, мастер всё равно спрашивает фреймворк или падает с неизвестным аргументом. Рабочий вид: `npm create vite@latest my-app -- --template vanilla`.

Вторая типичная ошибка — `npm run preview` сразу после правок в `src`, без `npm run build`. Preview показывает прошлый `dist`, поэтому в браузере старый код. Для текущих исходников нужен `npm run dev`.

Третья — открыть `index.html` двойным щелчком (`file://`). Модульный скрипт браузер с диска не загрузит. Страницу открывают через `npm run dev` или `npm run preview`.

## Итог

Vite — dev-сервер на нативных ES-модулях и отдельная продакшен-сборка через Rolldown. Проект создают командой `npm create vite@latest`, зависимости ставят `npm install`, в разработке запускают `npm run dev` (порт 5173), к публикации — `npm run build`, локальную проверку `dist` — `npm run preview` (порт 4173). От Webpack его отличает отсутствие полного бандла на старте dev-сервера.

Чтобы глубже разобраться с модулями JavaScript и сборкой фронтенда, приходите на курс [JavaScript для профессионалов](https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=vite) на PurpleSchool.
