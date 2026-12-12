# JavaDocs

<p align="left">
  <img src="https://img.shields.io/badge/License-GPL--3.0-blue.svg" alt="License: GPL-3.0">
  <img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white" alt="Java">
</p>

**[Русский](README.md)** · [English](README.en.md)

Коллекция небольших Java-классов, каждый из которых показывает возможности Javadoc на живом примере. Здесь нет библиотеки или приложения — это учебный справочник: открываете класс, читаете его Javadoc и видите, как тег выглядит в исходнике и что он делает в сгенерированной документации.

## Что внутри

| Класс | О чём |
|---|---|
| `org.baileyseye.JavaDoc` | Точка входа-заглушка со ссылками на основные разделы коллекции |
| `org.baileyseye.javadoc.HyperLinks` | Ссылки в Javadoc: `{@link}`, `{@linkplain}`, `<a href>`, `{@value}`, `@see`, ссылки на методы через `#`, `<pre>{@code}` для сниппетов |
| `org.baileyseye.javadoc.tags.LinkPlain` | Тег `{@linkplain}`: как выглядит ссылка с текстом и без него |
| `org.baileyseye.javadoc.tags.Pre` | Блок `<pre>` с `{@code}`: как вставлять в документацию форматированный код |
| `org.baileyseye.javadoc.tags.See` | Тег `@see`: ссылки на классы и на несуществующий класс (останется обычным текстом) |
| `org.baileyseye.javadoc.tags.UtilTags` | Служебные теги: `@author`, `@version`, `@since`, `@deprecated`, заголовки `<h1>`/`<h3>` |
| `org.baileyseye.docroot.inheritDoc` | Интерфейс с методом, чей Javadoc наследуется реализацией |
| `org.baileyseye.docroot.impl.inheritInheritDocImpl` | Реализация с `{@inheritDoc}` и ссылкой `@see <a href>` |
| `org.baileyseye.constants.Constants` | Вложенный интерфейс с константой, на которую ссылаются примеры |

## Как смотреть

Отдельного build-файла (Maven/Gradle) в репозитории нет — это набор исходников. Есть два способа:

1. **Читать в IDE.** Откройте папку проекта в IntelliJ IDEA или другой IDE и перейдите к классам из таблицы выше. Всплывающие подсказки покажут, как Javadoc рендерится.
2. **Сгенерировать HTML.** Из корня репозитория выполните:

```bash
javadoc -d docs -sourcepath src/main/java org.baileyseye org.baileyseye.javadoc org.baileyseye.javadoc.tags org.baileyseye.docroot org.baileyseye.docroot.impl org.baileyseye.constants
```

Готовая документация появится в папке `docs` — откройте `docs/index.html`. Если `javadoc` ругается на кодировку исходников, добавьте `-encoding windows-1251`.

Класс `JavaDoc` содержит метод `main`, но это заглушка для демонстрации `@see`, а не рабочее приложение: запускать её незачем.

## Структура

```
src/main/java/org/baileyseye/
├── JavaDoc.java                     # точка входа-заглушка
├── constants/
│   └── Constants.java               # константы для примеров {@value}
├── docroot/
│   ├── inheritDoc.java              # интерфейс с наследуемым Javadoc
│   └── impl/
│       └── inheritInheritDocImpl.java
└── javadoc/
    ├── HyperLinks.java              # ссылки и сниппеты
    └── tags/
        ├── LinkPlain.java
        ├── Pre.java
        ├── See.java
        └── UtilTags.java
```

## Кому пригодится

- Тем, кто пишет Javadoc и хочет быстро подсмотреть синтаксис тега.
- Тем, кто готовит документацию к библиотеке и хочет понять, как теги выглядят в готовом HTML.
- Преподавателям и студентам: каждый пример — короткий и самодостаточный.

## Лицензия

GNU General Public License v3.0 — см. [LICENSE](LICENSE).
