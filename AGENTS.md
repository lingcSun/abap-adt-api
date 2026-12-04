# abap-adt-api — Agent Instructions

TypeScript client library for SAP's ABAP Developer Tools (ADT) REST API. Fork of [marcellourbani/abap-adt-api](https://github.com/marcellourbani/abap-adt-api), published as `@lingc-sun/abap-adt-api`; upstream consumer vscode_abap_remote_fs, fork consumer `mcp-abap-adt`（不用相对链接，隔离 checkout 会断链）.

## Commands

```bash
npm run build   # tsc → build/（gitignored，勿手改产物）
npm test        # jest（--experimental-vm-modules）；无 ADT_URL 集成测试跳过
```

无 linter 配置——TypeScript strict 模式即代码质量门禁。

## Layout

`src/`：`api/` 每域一个模块（activate、debugger、atc…）；`AdtClient.ts` 约 120 个委托方法的薄客户端；`AdtHTTP.ts` 传输（CSRF/OAuth/session）；`AdtSession.ts` 会话基建；`EffectHttpClient.ts`/`AdtEffect.ts` effect HTTP 与 Effect 原生面；`AdtException.ts` 异常与类型守卫；`utilities.ts` XML 辅助；`test/`。**新增端点**：`src/api/<域>.ts` 写函数（首参 `AdtHTTP`）→ `AdtClient.ts` 加委托 → `index.ts` 导出类型。

## Fork Invariants

- **Fork 补丁少而聚焦**：一个提交只修一个行为缺陷，根因写全在提交信息里，便于上游合入后对冲（[rationale](.agents/notes/implemented/process/2026-09-18-fork-maintenance-policy.md)）。
- **版本号跟随上游 tag**：依赖范围可读为"上游某版 + fork 补丁"；merge 上游后重验 fork 补丁仍生效（[rationale](.agents/notes/implemented/process/2026-09-18-fork-maintenance-policy.md)）。
- **commit 分两类**：可上游（不含 scoped 包名与 agent 语料、能并入上游库）与 fork 专属（`(fork)` scope + `Fork-only: yes` 尾注）；可上游在前、fork 专属在后，`for-upstream` 指向可上游段顶端，发上游 PR 从它出发（[rationale](.agents/notes/implemented/process/2026-09-19-fork-upstream-commit-discipline.md)）。

## Conventions

- API 函数签名统一 `async function doThing(h: AdtHTTP, …): Promise<Result>`；`AdtClient` 方法仅委托。
- XML：fast-xml-parser 保留命名空间前缀（`adtcore:uri`），属性带 `@_` 前缀；重复元素用 `xmlArray()`，安全路径导航用 `xmlNode()`。
- 外部响应校验用 Effect Schema（`xmlArrayType`/`orUndefined`/`mixed` 助手）经 `validateParseResult()`，不引入 fp-ts/io-ts/axios。错误判别 `isAdtError()`/`isHttpError()`/`isLoginError()`，抛 `AdtErrorException`。
- 类型 PascalCase 无 `I` 前缀；不用 enum，用 const 对象或 union。
- 测试细则（setenv、runTest、testdata、破坏性开关）见 [README Testing](README.md#testing)。
- **npm 版本**：API 语义 semver——新端点/新类型 → minor，修复 → patch，破坏性 → major；fork 发布号跟随上游 tag 递增第三位。release commit（`chore(release): x.y.z`）集中版本号与 CHANGELOG，build+test 全绿后 publish 到 npmjs（[checklist](.agents/notes/implemented/process/2026-09-19-npm-release-versioning.md)）。

本文件预算 ≤ 2600 字符（中英文同口径）。超出先搬家（笔记或 README）、再压缩；确需更多才改数字并给理由。

## Agent Notes

Fork 维护政策与决策记录在 [.agents/notes/](.agents/notes/AGENTS.md)。非平凡变更必须在同一提交新增或更新至少一篇 Agent Note（[规则](.agents/notes/README.md#何时必须写)）；每篇新笔记触发 supersession 检查；服务端行为断言用 test-dont-assume 技能。门禁 `npm run verify:agents` 校验根文件预算、笔记格式与链接。
