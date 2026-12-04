# Agent Note: icfRequest 一等会话复用口

Status: implemented

## Problem

非 ADT 扩展（如 ZADT `/sap/bc/zadt_api`）需要与 ADT 共用 Dialog 会话（Cookie / CSRF / stateful lock），否则 `lockHandle` 跨会话无效。此前 MCP 私自桥接 `ADTClient.httpClient`，扩展契约藏在消费方，ADT 库没有稳定、可发现的会话复用面；同时又不希望把 ZADT 知识或插件框架塞进 ADT（少侵入）。

## Decision

在 `abap-adt-api` 增加最小一等口子：

- `src/api/icf.ts` 导出 `icfRequest(h: AdtHTTP, url, options)`，类型 `IcfRequestOptions` / `IcfResponse`
- `ADTClient.icfRequest(url, options)` 作为正式入口（仅委托，沿用「api 函数 + AdtClient 委托」惯例）
- 契约：成功与 SAP 应答的 HTTP 失败均返回 `{ status, body }`；认证/会话失败一律抛出（401、CSRF/会话过期、续期失败——即上游 `isAuthenticationFailure`，外加 401 的 ADT 异常），不吞掉 ADT 的重登语义；转换只认类型守卫（`isAdtError`/`isHttpError`/`isHttpClientException`），不做鸭子类型兜底
- 口子不含 ZADT 类型与路径白名单，唯一的路径规则是**拒绝绝对 URL**（`scheme://`）：请求携带会话凭据与 cookie，上游 `joinUrl` 允许绝对 URL 替换 baseURL，会把凭据发往别的主机；`/sap/bc/` 前缀隔离仍由调用方自律

## Alternatives considered

- **继续只暴露 `httpClient`**：零新增 API，但契约隐式、错误形态（抛异常 vs 返回 status）因扩展而异，MCP 必须永久持有私有适配器。
- **在 ADT 内建插件/扩展注册表**：侵入面大，违反「少改 ADT、外围补缺口」。
- **扩展自管登录**：两套会话，`lockHandle` 无法与 ADT lock/activate 串联。
- **命名为 `sharedSession`**：上游 10.0 起 `ADTClient.session` 指 cookie/CSRF 状态，「shared session」读起来像状态而非请求口；且「接口 + 工厂 + getter」不合仓库的「api 函数 + 委托」惯例。
- **命名为 `extensionRequest`**：上游的 `AdtExtension` / `ClientOptions.extensions` 专指请求中间件，换一个混淆换另一个。

## Consequences

- 扩展（MCP、`abap-zadt-api`）应改用 `client.icfRequest(url, options)`，删除私有 `httpClient` 桥接。
- `httpClient` 仍保留（既有调用方）；新代码优先 `icfRequest`。
- 命名定为 `icfRequest`：ADT 本身也是 ICF 服务，该名即「同一系统上 ADT 之外的 ICF 服务」，上游零冲突。
- 该变更是可上游的小表面（通用会话端口），不含 scoped 包名；可上游 commit 在 `feat/shared-session`（`for-upstream` 同步前移）上，向上游发 PR 从它出发——已提 [#73](https://github.com/marcellourbani/abap-adt-api/pull/73)。发版按 semver minor（新函数/类型/方法）。
- 合并上游 10.1.2 后复核发现两处缺陷并已修：原实现的鸭子类型兜底分支会误匹配上游新增的 `AdtSessionFailure`（它带 `status`/`response` getter）；stateful 下 401 被当普通结果返回，调用方会继续使用系统已释放的 `lockHandle`。原有 3 个测试把 `AdtHTTP` 整个 mock 掉，「共享 stateful 会话」零覆盖；测试现位于 `src/api/icf.test.ts`（13 例，含 stateful 标志与 `SAP_CONTEXTID` 回传的实证、`ADTClient` 入口）。
- 已知限制（继承自上游 `fromError`）：客户端本地异常会被折叠成 `AdtErrorException(500)` 且无 response，口子只能返回 `{ status: 500, body: "" }`，原始报错信息丢失。
- 本仓库的 jest 配置下测试文件的类型错误不会让套件失败，提交前须单独跑 `npx tsc -p tsconfig.test.json --noEmit`。
