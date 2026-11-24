# go-ianf-strict-ports

The plain values that ports exchange, shared by every project on [go-ianf-strict-baseline](https://github.com/ianflanagan1/go-ianf-strict-baseline). It's a library of only core: nothing here does I/O, so a project's core can build requests and queries and read responses and rows, and its shell can declare ports in these types. [go-ianf-strict-shared-code](https://github.com/ianflanagan1/go-ianf-strict-shared-code) implements those ports.

| Package | Values | Adapter in go-ianf-strict-shared-code |
|---|---|---|
| `httpmsg` | `Request`, `Response` | `httpsend` |
| `sqlmsg` | `Query`, `Rows`, `Result`, `Value`, and the `Tx` port for transactions | `sqlquery` |

## Usage

```go
import "github.com/ianflanagan1/go-ianf-strict-ports/core/httpmsg"
```

## Architecture

Its packages are under `core/`. `go tool go-ianf-strict-baseline map` lists each package's role. The rules are in `BASELINE.md`.
