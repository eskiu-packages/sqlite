# sqlite documentation

Guides and reference for sqlite. The [README](../README.md) has the overview.

<!-- pages -->
- [Platforms and the native library](native.md)
- [API reference](api.md): every public function and type
<!-- /pages -->

The SQL itself is documented by [SQLite](https://sqlite.org/lang.html).

## Reading and writing

`db.exec(sql)` runs SQL that has no values from outside, one statement or several. For the
rest, `db.prepare(sql)` makes a statement with parameters:

```eskiu
*Statement find = db.prepare("SELECT id, price FROM item WHERE name = :name AND price < :max")?;
defer find.free();
find.bind_text(find.param(":name"), name);
find.bind_double(find.param(":max"), 20.0);
while (find.step()?) {
    show(find.get_int(0), find.get_double(1));
}
```

- Parameters count from 1 and columns from 0.
- `bind_text` and `bind_blob` copy what they get. A wrong parameter number is the error of the
  next `step` or `run`.
- `run()` is for statements with no rows to read, and gives how many it changed. The statement
  can then be bound and run again, which is faster than preparing it each time.
- `get_text` and `get_blob` point into the statement until its next `step`: copy what you keep.
- `get_text` is null for NULL. For numbers, ask `is_null` first.
- A loop left before the last row keeps the database open for reading. `reset()` or `free()`
  the statement.

## Errors

A `Result`'s error is SQLite's text: `UNIQUE constraint failed: item.name`. The text stays
valid after the database is closed, until 16 more errors. `db.error_code()`, right after one,
is the code to decide by:

```eskiu
let added: Result<int64, string> = add.run();
if (added.ok == 0 && db.error_code() == SQLITE_CONSTRAINT_UNIQUE) { rename(); }
```

The codes are in `<sqlite/raw>`, which `<sqlite>` imports.

## Transactions

```eskiu
db.transaction(Result<bool, string>() {
    take.run()?;
    give.run()?;
    return Ok<bool, string>(true);
})?;
```

An error undoes everything since the start. Outside a transaction each statement is one of its
own, which waits for the disk: put many inserts in one. `begin()`, `commit()` and `rollback()`
do the same without a closure.

## Versions of the tables

```eskiu
string[2] steps = {
    "CREATE TABLE note (id INTEGER PRIMARY KEY, title TEXT NOT NULL)",
    "ALTER TABLE note ADD COLUMN done INTEGER NOT NULL DEFAULT 0",
};
db.migrate(&steps[0], 2)?;
```

A new file runs both; a file from the first version of the program, only the second. Add steps
at the end and leave the released ones as they are. A file from a newer version than the
program is refused, untouched.

## In an app

With [ui](https://github.com/eskiu-packages/ui), the file goes in the app's own directory:

```eskiu
String path;
String_appendf(&path, "%s/app.db", ui_data_dir());
```

Queries that take a moment go in a task, not in the block that draws.

## On the web

A page has no files, so its database is in memory (open `":memory:"`). `db.serialize(&size)`
gives its bytes and `sqlite_open_bytes(data, size)` opens them again: keep them in the page's
storage, as base64, when they are small, or on a server.

## Several threads or programs

Give each thread its own connection to the same file. One writes at a time and the others wait
for it, 5 seconds at most (`db.set_busy_timeout(ms)`), then fail with `database is locked`. To
let readers go on while one writes, set this once for the file:

```eskiu
db.exec("PRAGMA journal_mode = WAL")?;
```

`db.interrupt()`, from another thread, stops a long query. `db.backup(path)` copies a database
that is in use.

## What it sets

A connection starts with foreign keys enforced (`PRAGMA foreign_keys = ON`), which SQLite
leaves off, and `"text"` in double quotes is always a name, never a string.
