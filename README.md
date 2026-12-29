<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/eskiu-lang/eskiu/main/assets/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/eskiu-lang/eskiu/main/assets/logo-light.svg" alt="Eskiu logo" width="72">
  </picture>
</p>

<h2 align="center">sqlite</h2>
<p align="center">SQL databases in a file for Eskiu programs and apps, over SQLite.</p>
<p align="center"><sub>Part of the <a href="https://github.com/eskiu-lang">Eskiu</a> project</sub></p>
<p align="center">
  <a href="https://eskiu-lang.org">eskiu-lang.org</a> &nbsp;&middot;&nbsp;
  <a href="docs/README.md">Guide</a> &nbsp;&middot;&nbsp;
  <a href="docs/api.md">API</a> &nbsp;&middot;&nbsp;
  <a href="examples/">Examples</a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/eskiu-lang/eskiu">The language</a>
</p>

<p align="center">
  <a href="https://github.com/eskiu-packages/sqlite/actions/workflows/ci.yml?query=branch%3Adevelop"><img src="https://github.com/eskiu-packages/sqlite/actions/workflows/ci.yml/badge.svg?branch=develop" alt="CI"></a>
  <img src="https://img.shields.io/badge/version-0.1.0-6448d4" alt="Version 0.1.0">
  <img src="https://img.shields.io/badge/SQLite-3.55.0-orange" alt="SQLite 3.55.0">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

---

`sqlite` keeps an app's or a program's data in a [SQLite](https://sqlite.org) database: one
file, with tables, indexes, transactions and full-text search. The library comes with the
package, the same version on every platform.

- **Statements with parameters.** Text, integers, floating point, bytes and NULL go in with
  `bind_*` and come out with `get_*`, so values never mix with the SQL.
- **Transactions.** `db.transaction` keeps the changes of a block all or none, and one can be
  inside another.
- **Versions.** `db.migrate` runs the SQL each new version of a program adds, once per file.
- **Errors as a `Result`.** The text is SQLite's own, with codes to tell a duplicate from a
  full disk.
- **Full-text search, JSON, R-trees and math functions** are built in.
- **Every platform.** macOS, Linux, Windows, iOS, Android (64-bit) and the web, where the
  database lives in memory and can be saved as bytes.

## Notes

```eskiu
import <io>;
import <sqlite>;

Result<bool, string> notes(string title) {
    *Database db = sqlite_open("notes.db")?;
    defer db.close();
    db.exec("CREATE TABLE IF NOT EXISTS note (id INTEGER PRIMARY KEY, title TEXT NOT NULL)")?;

    *Statement add = db.prepare("INSERT INTO note (title) VALUES (?)")?;
    defer add.free();
    add.bind_text(1, title);
    add.run()?;

    *Statement all = db.prepare("SELECT id, title FROM note ORDER BY id")?;
    defer all.free();
    while (all.step()?) {
        printf("%lld %s\n", all.get_int(0), all.get_text(1));
    }
    return Ok<bool, string>(true);
}
```

[examples/notes.esk](examples/notes.esk) is the whole program.

## Documentation

- [Reading and writing](docs/README.md#reading-and-writing)
- [Transactions](docs/README.md#transactions)
- [Versions of the tables](docs/README.md#versions-of-the-tables)
- [In an app](docs/README.md#in-an-app) and [on the web](docs/README.md#on-the-web)
- [Several threads or programs](docs/README.md#several-threads-or-programs)
- [Platforms and the native library](docs/native.md)
- [API reference](docs/api.md): every public function and type

## Install

In an Eskiu package (Eskiu 0.19 or newer):

```bash
eskiuc add sqlite --git https://github.com/eskiu-packages/sqlite --rev v0.1.0
eskiuc build
```

The first build downloads the prebuilt library for your platform and checks its SHA-256.

## License

MIT. See [LICENSE](LICENSE). SQLite is in the public domain.
