# bidama-kueri

kueri (クエリ): queries — analysis authored in blue, SQL rendered as the bridge to DuckDB: a query IR, `:core`/`:duckdb` dialect layers, posture rungs, one renderer, ref→DAG

kueri (クエリ): a blue bidama: queries — analysis authored in blue, SQL rendered as the bridge to DuckDB

## Use

In a project's Bluefile:

```
source("bidama-kueri", "github:pleme-io/bidama-kueri", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("kueri", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/kueri/kueri.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/kueri` with its history.
