# Fizz for Orca

Syntax highlighting for Fizz migration files (`.fizz`), the migration DSL of Buffalo's
[pop](https://github.com/gobuffalo/pop) / [fizz](https://github.com/gobuffalo/fizz).

![Fizz highlighting in a dark theme](docs/screenshot.png)

*The screenshot is a render of this grammar's tokens on a made-up migration, not a capture of Orca's window.*

## What it highlights

- Table and column commands: `create_table`, `drop_table`, `rename_table`, `add_column`,
  `change_column`, `drop_column`, `rename_column`, `add_index`, `drop_index`, `rename_index`,
  `add_foreign_key`, `drop_foreign_key`, `sql` / `raw`, `exec`.
- Table-block methods on `t`: `Column`, `Timestamp`, `Timestamps`, `DisableTimestamps`,
  `PrimaryKey`, `Index`, `ForeignKey` (plus `PrimaryKeys`, `ColumnNames`, `HasColumns`).
- Option maps: known keys (`primary`, `null`, `default`, `default_raw`, `size`, `precision`,
  `scale`, `after`, `first`, `unique`, `name`, `on_delete`, `on_update`, `if_exists`, `match`,
  `timestamps`), bare or quoted; other keys (such as the table in a foreign-key reference) as properties.
- The column type string of `t.Column` / `add_column` / `change_column`.
- Strings (`"..."` with `\"`, and backtick strings), numbers, `true` / `false` / `nil`,
  `#` comments, and the Plush script keywords (`if`, `else`, `for`, `in`, `let`, `return`, ...).
- Go-template tags such as `{{ if eq .Dialect "postgres" }}`, which pop expands before running a migration.
- SQL inside `sql("...")`, ``sql(`...`)`` and the same forms of `raw(...)`, using a bundled MIT-licensed SQL grammar.
  Template tags inside these strings stay highlighted as template tags.

## What it does not do

- Fizz is a Plush *script*, not a Plush template, so `<% %>` tags are not highlighted. Fizz's
  only comment syntax is `#`; `//` is not a comment.
- SQL is highlighted only when the string starts right after `sql(` / `raw(` on the same line.
  Concatenated or variable SQL stays a plain string.
- No linting or validation, and the SQL grammar is generic (not PostgreSQL-specific).
- Column types are colored by position, not checked against a list.

## Install

Find **Fizz** in Orca's plugin catalog, or install it from the command line:

```sh
orca plugin install karazum/orca-fizz-syntax
```

It only adds highlighting and runs no code, so Orca installs it without asking for approval.
To work on it from a clone, run `orca plugin dev load .`.

## Development

```sh
orca plugin validate .
orca plugin check .
```

`fixtures/sample.fizz` is a made-up migration for trying the grammar.

## License

MIT. The bundled SQL grammar is MIT, copyright Microsoft; see `THIRD_PARTY_NOTICES.md`.
