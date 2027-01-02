# graphql

English | [简体中文](README.zh-CN.md)

Zero-dependency pure-Lin Sans-IO GraphQL (October 2021) lexer, flat-arena parser, fragment-expanding DoS validator, SDL parser, schema introspection, nested field resolver engine, and subscription support for [Lin](https://github.com/linlang-dev/lin) (`>=0.22.0`).

## Features

- **Zero-copy lexer**: handles comments, commas, BOM, CRLF/LF, numbers (no leading zeros), escapes (`\uXXXX`, surrogate pairs, `\u{...}`), and block strings (`"""..."""`) with spec indentation stripping; rejects NUL bytes and invalid control bytes.
- **Flat-arena AST**: stores operations, fragments, selections, values, arguments, directives, and variable definitions in contiguous `List` arenas linked by `NodeId = I32` (no recursive value enums).
- **Post-expansion DoS validator**: runs 3-color DFS fragment cycle detection (`.CycleDetected`) across all fragments before strictly enforcing `maxBytes`, `maxDepth`, `maxNodes`, `maxAliases`, and `maxComplexity` **after** named fragment expansion.
- **Immutable schema executor**: `Schema.Execute` takes read-only `self` with zero locks, supporting queries, mutations, variables with defaults and non-null checks, aliases, inline/named fragments, `@include`/`@skip`, `__typename`, nested JSON selection projection, and standard `{ "data": ..., "errors": [...] }` envelopes.
- **SDL parser (`src/sdl.lin`)**: `ParseSchemaSdl(sdl, limits)` builds a `SchemaModel` supporting `Scalar`, `Object`, `Interface`, `Union`, `Enum`, and `InputObject` definitions (`FindType`, `FormatTypeRef`).
- **Schema introspection (`src/introspection.lin`)**: `IntrospectSchemaJson`, `IntrospectTypeJson`, and `AttachIntrospection` expose `__schema` / `__type` metadata from a `SchemaModel`.
- **Nested field resolvers & subscriptions (`src/nested_sub.lin`)**: `GraphQlEngine` wraps `Schema` with per-type nested field resolvers (`AddTypeFieldResolver`) and push-style subscription dispatch (`AddSubscriptionField`, `Subscribe`).

## Installation

Add `lin-community/graphql` to your `lin.toml`:

```toml
[dependencies]
"lin-community/graphql" = "0.1.6"
```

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

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`, `0 unsafe`):

| Benchmark | `0.1.5` Baseline | `0.1.6` Optimized | Delta | Throughput | B/op | Allocs / op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchLexSmallQuery` | `1.1 us` | `902.7 ns` | **-16.6%** | `28.5 MB/s` | `1.0 KB` | `2` |
| `BenchParseMediumQuery` | `13.6 us` | `11.4 us` | **-16.8%** | `13.2 MB/s` | `4.3 KB` | `15` |
| `BenchValidateFragmentQuery` | `1.3 us` | `1.2 us` | **-10.7%** | `184.1 MB/s` | `0 B` | `0` |
| `BenchExecuteQuery5Fields` | `8.7 us` | `2.5 us` | **-71.5%** | `-` | `355 B` | `4` |

## Known Limitations

- Synchronous field resolvers and callback-based `Subscribe` only (no async DataLoader batching, `graphql-ws` wire transport, or Federation).
- Calling `Schema.Execute` directly on a `subscription` operation returns a structured `Validation` error; use `GraphQlEngine.Subscribe` to dispatch subscription handlers.

## License

[Apache-2.0](LICENSE)
