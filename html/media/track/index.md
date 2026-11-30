---
metaTitle: "Тег track в HTML: субтитры и дорожки для video"
metaDescription: "Тег track подключает к video и audio дорожку WebVTT: субтитры, captions, описания, главы и metadata, атрибуты kind, src, srclang, label и default."
author: Редакция PurpleSchool
title: "Тег track в HTML: субтитры и дорожки для video"
preview: "Как тегом track добавить субтитры и главы к video: формат WebVTT, виды дорожек и атрибуты srclang, label и default."
---

## Введение

Тег `<track>` подключает текстовую дорожку к [`<video>`](https://purpleschool.ru/knowledge-base/html/media/video) или [`<audio>`](https://purpleschool.ru/knowledge-base/html/media/audio). Браузер показывает субтитры поверх ролика и даёт выбрать дорожку в меню плеера, если у медиаэлемента есть `controls`.

Файл дорожки — WebVTT (обычно расширение `.vtt`).

## Синтаксис

```html
<video controls src="lesson.mp4">
  <track
    kind="subtitles"
    src="lesson.ru.vtt"
    srclang="ru"
    label="Русские"
    default>
  <track
    kind="subtitles"
    src="lesson.en.vtt"
    srclang="en"
    label="English">
</video>
```

`<track>` — пустой элемент. Его ставят внутрь `<video>` или `<audio>`, рядом с [`<source>`](https://purpleschool.ru/knowledge-base/html/media/source), если форматов несколько.

## Атрибуты

| Атрибут | Обязательность | Смысл |
| --- | --- | --- |
| `src` | да | URL файла `.vtt` |
| `kind` | нет, по умолчанию `subtitles` | Тип дорожки, см. ниже |
| `srclang` | да для `kind="subtitles"` | Язык дорожки, код BCP 47: `ru`, `en` |
| `label` | нет | Подпись в меню плеера. Пишите её для человека, не кодом языка |
| `default` | нет | Включить эту дорожку сразу. Булев атрибут, значение не нужно |

Двух `default` быть не должно: браузер включит первую подходящую дорожку, остальные останутся в меню.

## Виды kind

- `subtitles` — перевод или текст реплик. Нужен `srclang`.
- `captions` — реплики и звуковые ремарки для тех, кто не слышит дорожку. Язык обычно совпадает с языком ролика.
- `descriptions` — текстовое описание сцены для тех, кто не видит картинку. Часть браузеров читает его вслух.
- `chapters` — главы. Плеер может показать их как навигацию по таймлайну.
- `metadata` — данные для скрипта, зрителю не показываются. Читают через `video.textTracks`.

## Файл WebVTT

```vtt
WEBVTT

00:00:01.000 --> 00:00:04.000
Первая реплика.

00:00:04.500 --> 00:00:07.000
Вторая реплика.
```

Файл начинается со строки `WEBVTT`. Время — `часы:минуты:секунды.миллисекунды`. Стрелка между метками — `-->`.

Отдавайте `.vtt` с типом `text/vtt`. Если дорожка на другом домене, сервер должен разрешить CORS, иначе браузер её не подключит.

## Частые ошибки

- Обычный SRT подставлен вместо WebVTT: плеер молча не покажет текст. Конвертируйте в VTT.
- У субтитров нет `srclang` — разметка невалидна, дорожка может не попасть в меню.
- `default` стоит на дорожке не того языка, и зритель видит чужой текст, пока не откроет меню.
- У `<video>` нет `controls`, а своего меню дорожек нет — выбрать субтитры нельзя, даже если `default` не задан.

## См. также

- [Тег video](https://purpleschool.ru/knowledge-base/html/media/video) — плеер, к которому крепится дорожка.
- [Тег source](https://purpleschool.ru/knowledge-base/html/media/source) — выбор файла видео, это не субтитры.
- [Тег audio](https://purpleschool.ru/knowledge-base/html/media/audio) — `<track>` работает и у звука.
