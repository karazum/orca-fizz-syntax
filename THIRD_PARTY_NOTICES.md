# Third-party notices

## SQL grammar (`third_party/vscode-sql/sql.tmLanguage.json`)

TextMate grammar for SQL from `extensions/sql` in https://github.com/microsoft/vscode
(commit `af600487b1e94374d9f48f57cbf2cad24656b07f`), itself converted from
https://github.com/microsoft/vscode-mssql. Used to highlight the SQL inside
`sql(...)` and `raw(...)`. The only change is its `scopeName`, from `source.sql` to
`source.fizz-embedded-sql`, so it cannot collide with another SQL grammar. Licensed under the MIT License, copyright Microsoft Corporation;
the full text is in `third_party/vscode-sql/LICENSE.txt`.
