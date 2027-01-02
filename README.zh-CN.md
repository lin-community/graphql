# graphql

[English](README.md) | 简体中文

零依赖纯 [Lin](https://github.com/linlang-dev/lin)（`>=0.22.0`）Sans-IO GraphQL（October 2021）词法器、扁平 Arena 解析器、片段展开防 DoS 校验器、SDL 解析器、Schema 自省、嵌套解析器引擎与订阅支持。

## 核心特性

- **零拷贝词法器**：完整支持注释、逗号、BOM、CRLF/LF、数字字面量（禁止前导零）、字符串转义（`\uXXXX`、代理对、`\u{...}`）以及遵循规范缩进裁剪的块字符串（`"""..."""`），严格拒绝 NUL 与非法控制字节。
- **扁平 Arena AST**：操作、片段、选择集、输入值、参数、指令与变量定义全部存入扁平 `List` 池并通过 `NodeId = I32` 索引连接，杜绝值类型递归枚举。
- **片段展开后防 DoS 校验**：先执行全片段三色 DFS 环检测（返回 `.CycleDetected`），再在**命名片段展开之后**严格计数并拦截 `maxBytes`、`maxDepth`、`maxNodes`、`maxAliases` 与 `maxComplexity`。
- **不可变 Schema 执行器**：`Schema.Execute` 以只读 `self` 运行且零锁竞争，支持查询、变更、变量默认值与非空校验、别名、内联与命名片段、`@include`/`@skip`、`__typename`、嵌套 JSON 选择集投影以及标准 `{ "data": ..., "errors": [...] }` 信封输出。
- **SDL 解析器（`src/sdl.lin`）**：`ParseSchemaSdl(sdl, limits)` 构建 `SchemaModel`，覆盖 `Scalar`、`Object`、`Interface`、`Union`、`Enum` 与 `InputObject` 定义（`FindType`、`FormatTypeRef`）。
- **Schema 自省（`src/introspection.lin`）**：`IntrospectSchemaJson`、`IntrospectTypeJson` 与 `AttachIntrospection` 基于 `SchemaModel` 输出 `__schema` / `__type` 元数据。
- **嵌套字段解析器与订阅（`src/nested_sub.lin`）**：`GraphQlEngine` 在 `Schema` 之上提供按类型的嵌套字段解析器（`AddTypeFieldResolver`）与回调式订阅分发（`AddSubscriptionField`、`Subscribe`）。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/graphql" = "0.1.6"
```

## 快速上手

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

## 独立解析与校验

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

## 安全不变式

1. **片段循环检测**：自循环（`A -> A`）、间接循环（`A -> B -> C -> A`）及未被引用的孤立循环片段均返回 `GqlErrorKind.CycleDetected`。
2. **展开后硬预算**：`maxDepth`、`maxNodes`、`maxAliases`、`maxComplexity` 全部在片段展开视图上严格计数，阻断隐藏在片段内的深度炸弹、别名放大攻击（`...Frag ...Frag ...Frag`）及指数级片段膨胀炸弹（`F0 -> ...F1 ...F1`），统一快速返回 `GqlErrorKind.LimitExceeded`。
3. **复杂度下限钳制**：注册的负复杂度会被钳制为 `0`，防止抵消重字段开销绕过预算。
4. **分配前拦截**：`maxBytes` 与语法嵌套/节点上限在写入 Arena 之前完成校验。

## Performance Baselines

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`lin bench --opt speed --time 100ms --samples 3 .`，`0 unsafe`）实测对比：

| 基准测试 | `0.1.5` 基线 | `0.1.6` 优化后 | 耗时变化 | 吞吐量 | B/op | Allocs / op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchLexSmallQuery` | `1.1 us` | `902.7 ns` | **-16.6%** | `28.5 MB/s` | `1.0 KB` | `2` |
| `BenchParseMediumQuery` | `13.6 us` | `11.4 us` | **-16.8%** | `13.2 MB/s` | `4.3 KB` | `15` |
| `BenchValidateFragmentQuery` | `1.3 us` | `1.2 us` | **-10.7%** | `184.1 MB/s` | `0 B` | `0` |
| `BenchExecuteQuery5Fields` | `8.7 us` | `2.5 us` | **-71.5%** | `-` | `355 B` | `4` |

## Known Limitations

- 仅支持同步字段解析器与回调式 `Subscribe`（不含异步 DataLoader 批处理、`graphql-ws` 网络传输层与 Federation 联邦网关）。
- 直接通过 `Schema.Execute` 执行 `subscription` 操作时返回结构化 `Validation` 错误；订阅请使用 `GraphQlEngine.Subscribe`。

## 许可证

[Apache-2.0](LICENSE)
