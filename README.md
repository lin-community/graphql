# graphql

Zero-dependency pure-Lin Sans-IO GraphQL (October 2021) lexer, flat-arena parser, fragment-expanding DoS validator, and immutable schema executor for [Lin](https://github.com/linlang-dev/lin) (`>=0.20.0`).

## Features

- **Zero-copy lexer**: handles comments, commas, BOM, CRLF/LF, numbers (no leading zeros), escapes (`\uXXXX`, surrogate pairs, `\u{...}`), and block strings (`"""..."""`) with spec indentation stripping; rejects NUL bytes and invalid control bytes.
- **Flat-arena AST**: stores operations, fragments, selections, values, arguments, directives, and variable definitions in contiguous `List` arenas linked by `NodeId = I32` (no recursive value enums).
- **Post-expansion DoS validator**: runs 3-color DFS fragment cycle detection (`.CycleDetected`) across all fragments before strictly enforcing `maxBytes`, `maxDepth`, `maxNodes`, `maxAliases`, and `maxComplexity` **after** named fragment expansion.
- **Immutable schema executor**: `Schema.Execute` takes read-only `self` with zero locks, supporting queries, mutations, variables with defaults and non-null checks, aliases, inline/named fragments, `@include`/`@skip`, `__typename`, nested JSON selection projection, and standard `{ "data": ..., "errors": [...] }` envelopes.

## Quick Start

```lin
import graphql

fun ResolvePing(argsJson: String, parentJson: String) -> String ! graphql.GqlError {
	_ = argsJson
	_ = parentJson
	.Ok("\"pong\"")
}

fun ResolveUser(argsJson: String, parentJson: String) -> String ! graphql.GqlError {
	_ = argsJson
	_ = parentJson
	.Ok("{\"id\":1,\"name\":\"Alice\",\"role\":\"admin\"}")
}

fun RunExample() -> String {
	var schema = graphql.Schema.New()
	schema.AddQueryField("ping", 1, ResolvePing)
	schema.AddQueryField("user", 5, ResolveUser)

	let req = graphql.GraphQlRequest{
		query: "query Get($show: Boolean = true) { ping account: user(id: 1) @include(if: $show) { id name } }"
		operationName: "Get"
		variablesJson: "{\"show\":true}"
	}
	let resp = schema.Execute(req, graphql.GqlLimits.Default())
	resp.ToJson()
}
```

## Standalone Parsing & Validation

```lin
let limits = graphql.GqlLimits{
	maxBytes: 262144
	maxDepth: 16
	maxNodes: 4096
	maxAliases: 32
	maxComplexity: 500
}
match graphql.ParseDocument("{ ping }", limits) {
	.Ok(doc) => doc.NodeCount()
	.Err(err) => panic(err.ToString())
}
```

## Security Invariants

1. **Fragment cycle rejection**: self-cycles (`A -> A`), indirect cycles (`A -> B -> C -> A`), and unused fragment cycles all fail with `GqlErrorKind.CycleDetected`.
2. **Post-expansion budgets**: `maxDepth`, `maxNodes`, `maxAliases`, and `maxComplexity` are enforced on the expanded execution view so hidden fragment depth, alias amplification (`...Frag ...Frag ...Frag`), and exponential fragment bombs (`F0 -> ...F1 ...F1`) fail fast with `GqlErrorKind.LimitExceeded`.
3. **Complexity clamping**: negative field complexities are clamped to `0` so cheap fields cannot offset expensive ones.
4. **Pre-allocation bounds**: `maxBytes` and syntax nesting/node limits are checked before allocating AST entries.

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on `lin 0.20.2` (`aarch64-macos`, warmup `50ms`):

| Benchmark | Median | +/- | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchLexSmallQuery` | `6.3 us` | `3.6%` | `4.1 MB/s` | `1.2 KB` | `3` |
| `BenchParseMediumQuery` | `70.1 us` | `2.5%` | `2.1 MB/s` | `7.6 KB` | `42` |
| `BenchValidateFragmentQuery` | `12.6 us` | `17.8%` | `17.5 MB/s` | `577 B` | `7` |
| `BenchExecuteQuery5Fields` | `53.7 us` | `13.4%` | `-` | `4.1 KB` | `26` |

## Known Limitations

- Synchronous field resolvers only (no async DataLoader batching or `graphql-ws` subscriptions).
- Executing a `subscription` operation returns a structured `Validation` error.
- No GraphQL Schema Definition Language (SDL) parser, schema introspection (`__schema`/`__type`), or Federation support.
- Nested selection projection operates on the JSON document returned by a root resolver rather than invoking per-nested-field resolvers.

## License

[Apache-2.0](LICENSE)
