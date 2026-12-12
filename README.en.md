# JavaDocs

<p align="left">
  <img src="https://img.shields.io/badge/License-GPL--3.0-blue.svg" alt="License: GPL-3.0">
  <img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white" alt="Java">
</p>

**[English](README.en.md)** · [Русский](README.md)

A collection of small Java classes, each demonstrating a Javadoc capability on a live example. This is not a library or an application — it is a study reference: open a class, read its Javadoc, and see how the tag looks in the source and what it does in the generated documentation.

## What's inside

| Class | What it covers |
|---|---|
| `org.baileyseye.JavaDoc` | A placeholder entry point linking to the main sections of the collection |
| `org.baileyseye.javadoc.HyperLinks` | Links in Javadoc: `{@link}`, `{@linkplain}`, `<a href>`, `{@value}`, `@see`, member links via `#`, `<pre>{@code}` for snippets |
| `org.baileyseye.javadoc.tags.LinkPlain` | The `{@linkplain}` tag: what a link with and without a label looks like |
| `org.baileyseye.javadoc.tags.Pre` | The `<pre>` block with `{@code}`: how to embed formatted code in documentation |
| `org.baileyseye.javadoc.tags.See` | The `@see` tag: links to classes and to a non-existent class (it stays plain text) |
| `org.baileyseye.javadoc.tags.UtilTags` | Utility tags: `@author`, `@version`, `@since`, `@deprecated`, `<h1>`/`<h3>` headings |
| `org.baileyseye.docroot.inheritDoc` | An interface with a method whose Javadoc is inherited by the implementation |
| `org.baileyseye.docroot.impl.inheritInheritDocImpl` | An implementation with `{@inheritDoc}` and an `@see <a href>` link |
| `org.baileyseye.constants.Constants` | A nested interface with a constant referenced by the examples |

## How to view it

There is no build file (Maven/Gradle) in the repository — it is a set of sources. There are two ways:

1. **Read it in an IDE.** Open the project folder in IntelliJ IDEA or another IDE and navigate to the classes from the table above. Popups will show how the Javadoc renders.
2. **Generate HTML.** From the repository root run:

```bash
javadoc -d docs -sourcepath src/main/java org.baileyseye org.baileyseye.javadoc org.baileyseye.javadoc.tags org.baileyseye.docroot org.baileyseye.docroot.impl org.baileyseye.constants
```

The generated documentation appears in the `docs` folder — open `docs/index.html`. If `javadoc` complains about the source encoding, add `-encoding windows-1251`.

The `JavaDoc` class contains a `main` method, but it is a placeholder demonstrating `@see`, not a working application: there is no reason to run it.

## Project layout

```
src/main/java/org/baileyseye/
├── JavaDoc.java                     # placeholder entry point
├── constants/
│   └── Constants.java               # constants for the {@value} examples
├── docroot/
│   ├── inheritDoc.java              # interface with inherited Javadoc
│   └── impl/
│       └── inheritInheritDocImpl.java
└── javadoc/
    ├── HyperLinks.java              # links and snippets
    └── tags/
        ├── LinkPlain.java
        ├── Pre.java
        ├── See.java
        └── UtilTags.java
```

## Who it is for

- People who write Javadoc and want a quick syntax reference for a tag.
- People preparing documentation for a library and wanting to see how tags render in the final HTML.
- Teachers and students: every example is short and self-contained.

## License

GNU General Public License v3.0 — see [LICENSE](LICENSE).
