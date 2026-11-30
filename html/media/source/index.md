---
metaTitle: "Тег source в HTML: несколько источников для video и audio"
metaDescription: "Тег source задаёт альтернативный файл для video, audio и picture: атрибуты src, type, media и srcset и то, как браузер выбирает источник."
author: Редакция PurpleSchool
title: "Тег source в HTML: несколько источников для video и audio"
preview: "Как тегом source указать несколько форматов для video и audio, зачем нужен type и чем source внутри picture отличается от медиаплеера."
---

## Введение

Тег `<source>` описывает один вариант медиафайла внутри [`<video>`](https://purpleschool.ru/knowledge-base/html/media/video), [`<audio>`](https://purpleschool.ru/knowledge-base/html/media/audio) или `<picture>`. Сам по себе он ничего не показывает: родительский элемент перебирает вложенные `<source>` и берёт первый подходящий.

Так в разметку кладут и MP4, и WebM, не дублируя плеер и не определяя поддержку формата скриптом.

## Синтаксис

`<source>` — пустой элемент, закрывающий тег не нужен.

```html
<video controls width="640">
  <source src="lesson.webm" type="video/webm">
  <source src="lesson.mp4" type="video/mp4">
  Ваш браузер не воспроизводит видео.
</video>
```

Браузер идёт сверху вниз и останавливается на первом источнике, который умеет воспроизвести. Текст после `<source>` виден только если не поддерживается сам `<video>` или `<audio>`.

Если у `<video>` или `<audio>` уже стоит атрибут `src`, вложенные `<source>` игнорируются. Один адрес — на родителе, несколько — только через `<source>`.

## Атрибуты

| Атрибут | Где нужен | Зачем |
| --- | --- | --- |
| `src` | video, audio, picture | Адрес файла или изображения |
| `type` | video, audio | MIME-тип, например `video/mp4` или `audio/mpeg`. Браузер отсекает формат до загрузки |
| `media` | picture | Медиазапрос: этот источник берут, только если условие выполняется |
| `srcset` | picture | Набор URL и дескрипторов ширины или плотности |
| `sizes` | picture | Ожидаемая ширина слота, чтобы выбрать файл из `srcset` |
| `width`, `height` | picture | Размеры конкретного кандидата, чтобы зарезервировать место |

`type` стоит указывать всегда. Без него браузер может начать качать файл и только потом понять, что кодек не поддерживается.

В `type` можно добавить кодеки: `type="video/webm; codecs='vp9, opus'"`. Тогда отсекается и контейнер, и неподдерживаемый кодек.

## Аудио

```html
<audio controls>
  <source src="podcast.ogg" type="audio/ogg">
  <source src="podcast.mp3" type="audio/mpeg">
</audio>
```

Порядок такой же: сначала предпочтительный формат, затем запасной. Управление плеером задаёт родительский `<audio>`, не `<source>`.

## Картинка

В `<picture>` у `<source>` обычно нет одного `src`. Браузер выбирает источник по `media` и `srcset`, а запасной файл лежит в `<img>`:

```html
<picture>
  <source
    media="(min-width: 800px)"
    srcset="cover-wide.webp"
    type="image/webp">
  <source srcset="cover.webp" type="image/webp">
  <img src="cover.jpg" alt="Обложка урока" width="800" height="450">
</picture>
```

`<img>` обязателен: это и запасной вариант, и источник доступного имени.

## Частые ошибки

- Несколько файлов и одновременно `src` у `<video>` или `<audio>` — сработает только `src` родителя.
- Одинаковый файл в разных `<source>` без разного `type` не добавляет совместимости.
- Пустой `type` или тип, не совпадающий с файлом: браузер пропускает подходящий источник или качает лишнее.
- В `<picture>` забыт `<img>` — у части браузеров и у скринридеров не остаётся изображения.

## См. также

- [Тег video](https://purpleschool.ru/knowledge-base/html/media/video) — плеер, атрибуты и форматы.
- [Тег audio](https://purpleschool.ru/knowledge-base/html/media/audio) — звук на странице.
- [Тег track](https://purpleschool.ru/knowledge-base/html/media/track) — субтитры и дорожки рядом с `<source>`.
