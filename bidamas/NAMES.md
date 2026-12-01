# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Legacy prefixes

| bidama | prefix | since |
|---|---|---|
| `kueri` | `q_` | 0.1.1 |

## Moved names

| bidama | old | new | since |
|---|---|---|---|
| `kueri` | `col_names` | `kueri::names_of` | 0.1.2 |
| `kueri` | `key_names` | `kueri::names_of` | 0.1.2 |
| `kueri` | `refusal_kind` | `kyohi::kind` | 0.1.2 |
| `kueri` | `refusal_why` | `kyohi::why` | 0.1.2 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `kueri` | クエリ | queries — analysis authored in blue, SQL rendered as the bridge to DuckDB: a query IR, `:core`/`:duckdb` dialect layers, posture rungs, one renderer, ref→DAG | 2026-09-23 | KEEP_WITH_NOTE | Katakana loanword, the plain word a Japanese engineer uses for a database query (SQLクエリ), written honestly like `deeta` and `shisutemu`. Clean with controls (`shikumi` = 1466 files, `caixa` = 138 dirs): 0 repo dirs, 0 design docs, 0 `keywords.tlisp` or `org.yaml` rows, 0 hits in blue or makoto; the one content hit is Adminer's vendored Indonesian locale (`adminer/lang/id.inc.php`), where *kueri* is Indonesian for "query" — the same gloss, not a claim. **`toiawase` (問い合わせ, the Q of 構造化問い合わせ言語 = SQL) was the first choice and is REJECTED:** it contains `awase`, a live pleme-io repo, so every search for that primitive would also return this package (the `kika`→`kikai` direction); and 問い合わせ reads first as a customer inquiry — its four vendored hits are all contact-form strings. Near-homophones `kura`, `kurage`, `kurayami` and sibling `kumiawase` share only `ku`. Adjacent SENSES, recorded rather than merged: `dialeto` (a design-tier relational sub-IR, gloss "dialect" — here dialects are a feature, not the name); `sql-synthesizer` (Rust DDL AST, no SELECT); makoto's private `bunseki` (analysis — it RUNS SQL; kueri BUILDS it, and bunseki's `run_sql` duplicates `q_duckdb`). Every definition carries the `q_` prefix. |
