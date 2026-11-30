---
metaTitle: "Хук updated во Vue: что делать после обновления DOM"
metaDescription: "Хук updated во Vue вызывается после того, как реактивные данные уже записаны в DOM. Разбор Options API, onUpdated и отличий от beforeUpdate и mounted."
author: Редакция PurpleSchool
title: "Хук updated во Vue — после обновления DOM"
preview: "Когда Vue вызывает updated и onUpdated, чем хук отличается от beforeUpdate и mounted и почему в нём нельзя безусловно менять состояние."
---

## Введение

`updated` — хук жизненного цикла Vue. Он вызывается после того, как компонент перерисовал DOM из‑за изменения реактивных данных. К этому моменту виртуальный DOM уже сверен с предыдущим, а реальные узлы соответствуют новому состоянию.

Хук есть в Options API (`updated`) и в Composition API (`onUpdated` из `vue`).

Соседние точки того же цикла:

- [`beforeUpdate`](https://purpleschool.ru/knowledge-base/vue/lifecycle/before_update) — данные уже новые, DOM ещё старый;
- `updated` — и данные, и DOM новые;
- [`mounted`](https://purpleschool.ru/knowledge-base/vue/lifecycle/mounted) — первая вставка в документ, дальше на каждое изменение приходит уже `updated`.

Проверка сервиса после релиза, миграции и откат разобраны в статье [состояние системы после обновления](https://purpleschool.ru/knowledge-base/microservices/reliability/sostoyanie-sistemy-posle-obnovleniya).

## Когда хук срабатывает

1. Меняется реактивное поле (`ref`, `reactive`, `data`).
2. Vue планирует перерисовку на ближайший тик.
3. Вызывается `beforeUpdate`.
4. Строится новый виртуальный DOM и патчится реальный.
5. Вызывается `updated` / `onUpdated`.

Первый рендер хук не получает: для него есть `mounted` и `onMounted`. Если данные не менялись, `updated` тоже не вызывается. Смена родителя, которая не затрагивает этот компонент, его `updated` не запускает.

После хука DOM можно измерять: `offsetHeight`, `getBoundingClientRect`, положение скролла. Читать те же величины в `beforeUpdate` — значит смотреть на предыдущий кадр.

## Options API

```vue
<template>
  <p ref="label">Счётчик: {{ count }}</p>
  <button type="button" @click="count++">Плюс</button>
</template>

<script>
export default {
  data() {
    return { count: 0 };
  },
  mounted() {
    console.log('первый кадр', this.$refs.label.textContent);
  },
  beforeUpdate() {
    console.log('DOM ещё прежний', this.$refs.label.textContent);
  },
  updated() {
    console.log('DOM уже новый', this.$refs.label.textContent);
  },
};
</script>
```

После клика сначала печатается строка из `beforeUpdate` со старым числом, затем строка из `updated` с новым.

## Composition API

```vue
<script setup>
import { onMounted, onUpdated, ref } from 'vue';

const count = ref(0);
const label = ref(null);

onMounted(() => {
  console.log('mounted', label.value.textContent);
});

onUpdated(() => {
  console.log('updated', label.value.textContent);
});
</script>

<template>
  <p ref="label">Счётчик: {{ count }}</p>
  <button type="button" @click="count++">Плюс</button>
</template>
```

`onUpdated` регистрируют синхронно в `setup`. Колбэк, повешенный после `await` в `setup`, Vue не привяжет к компоненту.

## Что уместно делать

- Прочитать уже обновлённый DOM: размер, фокус, позицию, если от этого зависит сторонний виджет.
- Сообщить библиотеке, которая не следит за Vue, что разметка изменилась (график, карта, подсветка кода).
- Записать отладочный лог на время поиска лишних перерисовок.

Состояние в `updated` меняют только если это не повторит тот же самый апдейт. Безусловный `count.value++` внутри хука зацикливает перерисовку: каждое изменение снова вызывает `updated`.

Если нужно дождаться DOM после конкретной записи в состояние, из обработчика вызывают `nextTick`, а не постоянный хук:

```js
import { nextTick } from 'vue';

async function addItem() {
  items.value.push('новый');
  await nextTick();
  listRef.value.lastElementChild.scrollIntoView();
}
```

`updated` срабатывает на любую перерисовку компонента. `nextTick` привязан к одному месту в коде.

## Чем не заменять хук

- Старт запроса за данными — `mounted` / `onMounted` или `setup`. В `updated` запрос уйдёт на каждый ввод в поле.
- Подписка на событие окна без снятия — подписка продублируется. Слушатель вешают в `mounted` и снимают в `unmounted`.
- Тяжёлая работа на каждый кадр. Хук не батчит ваши вычисления: фильтруйте условие сами или не подписывайтесь на него.

## См. также

- [beforeUpdate](https://purpleschool.ru/knowledge-base/vue/lifecycle/before_update) — кадр до патча DOM.
- [mounted](https://purpleschool.ru/knowledge-base/vue/lifecycle/mounted) — компонент уже в документе первый раз.
- [Хуки жизненного цикла](https://purpleschool.ru/knowledge-base/vue/lifecycle/hooks) — общий обзор этапов.
