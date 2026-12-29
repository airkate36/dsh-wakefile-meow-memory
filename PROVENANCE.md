# PROVENANCE — meow-memory@0.44.0 本地 fork 基线

> 本文件由 F 档机械解包任务生成（2026-12-30）。记录基线来源、还原方法与已知缺口；不做业务代码修改。

## 1. 上游身份（来自已安装包的 package.json 与 LICENSE）

- 包名：`meow-memory`
- 版本：`0.44.0`
- 仓库声明（package.json `repository.url`）：`git+https://github.com/Phant0Meow/dsh-meow-memory.git`（仅声明，未联网访问、未取得 git 历史）
- 许可证：`MIT + NO CLAUDE License (MITNC-1.0)`；`SPDX-License-Identifier: LicenseRef-MITNC-1.0`；版权行 `Copyright (c) 2026 Phant0Meow`。LICENSE 原文已逐字节复制到基线根目录。
- 读取范围：仅已安装桌面包目录 `...\node_modules\meow-memory\` 内的包文件；未读取该包之外的 profile 配置、锁文件、数据或凭据。
- 写入范围：仅 `E:\xii\su\state\tmp\wp15-meow-fork\` 与本报告。未修改 live 安装包、旧 wp15 树、新重放树或真实 SQLite；未联网、未 git init/commit/push、未运行 meow/DSH 插件。

## 2. 来源文件哈希（SHA-256，源与基线内副本逐字节一致）

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `package.json` | 2,419 | `9c757398e91ab1ee26ffefee5ff04552bd9c50421b42b638bd0cb2d68aff8c8f` |
| `LICENSE` | 5,258 | `ead596088d5df0645b0251171afcf49f307759444bc4b42a1ee8b396d1e59a33` |
| `lib/index.js` | 314,966 | `25e53a3b9c75da8e07cf7fa4ca1d262c2be50b540acbb0bd4429510fc22c4a79` |
| `lib/client.js` | 208,972 | `314beb9801f7534d2d050f4081bfc82323289afd78b626c3987059a9801ff38f` |
| `lib/index.js.map` | 968,345 | `a59a04659dd134533dea8755e15c59099e819aea1c30b4d047e31346b050c070` |
| `lib/client.js.map` | 585,194 | `a9f1693b6ca49152795ccabee90decc8fcea43c2bc144c53bc722a5803700734` |
| `CHANGELOG.md` | 149,730 | `e2e5a02c0f754705a69c4000a471e67e1b1a3ac1c3a230580d67774ab290a43a` |

全部 58 个分发文件的哈希见 `DIST-MANIFEST.sha256`。

## 3. 还原方法与不变量

- 运行时：Node `v24.22.1`（未引入任何第三方依赖，未执行包内脚本）。
- 解析 `lib/index.js.map` 与 `lib/client.js.map`（version 3，无 `sourceRoot`、无 `file` 字段），要求 `sources` 与 `sourcesContent` 长度一致且每条文本为非空字符串。
- 路径规则：把反斜杠转 `/`；拒绝含 NUL/冒号（盘符）、以 `/` 开头、空路径段、或含 `..` 的 source；仅接受 `../src/<path>` 或 `src/<path>`，规范化后必须落在 fork 的 `src/` 之下；保留相对结构。
- 去重与冲突：同一目标源路径若被多个 map 指向，逐字符比对内容，不一致即停止并报告；一致则保留一份并记录两份来源。
- 写出：UTF-8 原样写入，不做格式化、不增删内容、不改换行；写后回读逐字节校验。分发文件自安装包复制后回读逐字节比对。
- 还原结果未经过 TypeScript 编译、测试或运行。

## 4. 数量与共享源

| 项目 | 数值 |
| --- | ---: |
| source map 数 | 2 |
| map sources 条目总数 | 42（index 19 + client 23） |
| 去重后还原源码文件 | 40 |
| 还原源码总字节 | 922,391 |
| 还原源码总行数（含末尾空行，按 `\n` 切分） | 17,037 |
| 复制的分发文件 | 58 |
| 分发文件总字节 | 2,547,767 |

| map | 字节 | SHA-256 | sources |
| --- | ---: | --- | ---: |
| `lib/index.js.map` | 968,345 | `a59a04659dd134533dea8755e15c59099e819aea1c30b4d047e31346b050c070` | 19 |
| `lib/client.js.map` | 585,194 | `a9f1693b6ca49152795ccabee90decc8fcea43c2bc144c53bc722a5803700734` | 23 |

共享源（两 map 各含一份，内容一致）：

- `src/defaults.ts`：lib/index.js.map[6] 与 lib/client.js.map[22]，两份内容逐字符一致（sha256 `4a20b29e51a45b4a8b321653d6041bd7279e130195f31ee62ef4db330f8314fe`），去重保留一份。
- `src/source.ts`：lib/index.js.map[13] 与 lib/client.js.map[6]，两份内容逐字符一致（sha256 `5fefca37c2a06af137abfc2e63168ef3530cb2e52dc41a1b943341c0262228bb`），去重保留一份。

## 5. 原始发布物（逐字节复制自安装包，未改动）

共 58 个文件，保持安装包内相对路径：`package.json`、`LICENSE`、`README.md`、`README.en.md`、`README.pt-br.md`、`CHANGELOG.md`、`cordis.patch.yml`、`lib/index.js`、`lib/client.js`、`lib/index.js.map`、`lib/client.js.map`、`lib/prompts/**`（en / pt-br / zh 及 `lib/prompts/README.md`）、`docs/**`（中英共 8 篇），以及随包发布的 `src/i18n/README.md`、`src/prompts/README.md`。完整清单与 SHA-256 见 `DIST-MANIFEST.sha256`。

未复制：`node_modules`、缓存、临时文件；包内清单无这些条目，也无数据库文件、无符号链接或重解析点。复制前按文件名核对，未发现含凭据/数据库命名的文件。

`sourceMappingURL` 保留原样（因 `lib/*.js` 原样复制）：`lib/index.js:7216` 为 `//# sourceMappingURL=index.js.map`；`lib/client.js:4547` 为 `//# sourceMappingURL=client.js.map`。

## 6. 由 source map 重建的源码（非直接发布物）

以下文件来自嵌在两个 map 的 `sourcesContent` 原文，属于打包时快照，不是上游 git 工作树，未验证与上游仓库 HEAD 一致：

| 路径 | 字节 | SHA-256 | 来源 map |
| --- | ---: | --- | --- |
| `src/index.ts` | 190,035 | `459e493365956126604f836a1169a931a905e8cfc5ec14306670c1319ad26359` | `index.js.map` |
| `src/db.ts` | 56,469 | `9dff8d9c683a2c6b4d8c966bda91d2348ac6126771624248f70563f496222dae` | `index.js.map` |
| `src/prompt-loader.ts` | 7,194 | `d4e79044f7f5d4896607b02e192fc8c79925ad18edca3c1203929f07f57731bd` | `index.js.map` |
| `src/home-dir.ts` | 8,885 | `2f190207446236e2249c9c27ccaffb86bd50cc77d9bc2d9393899055ffce791d` | `index.js.map` |
| `src/trust.ts` | 8,436 | `bc62368ea99221ec05cc9910925a4ac6d17523242f8775733a7554b780d58176` | `index.js.map` |
| `src/delegate.ts` | 2,610 | `b817bcc9f8e1377240bcb37c2cddb2a9fc735f4236bb7d4c32b97b77339dee61` | `index.js.map` |
| `src/defaults.ts` | 4,501 | `4a20b29e51a45b4a8b321653d6041bd7279e130195f31ee62ef4db330f8314fe` | `index.js.map` + `client.js.map` |
| `src/dream.ts` | 80,827 | `558e241ed888fe30d0e26120b1b8e97b5e53a758d334b75b795150d19c75c7ce` | `index.js.map` |
| `src/migrate-v0.ts` | 16,962 | `9cc0452c213ce784ed72047a073dd1e8ff236ce8d9d2d7666a54689a193e4d22` | `index.js.map` |
| `src/inject.ts` | 36,032 | `96545dbc88310c9c3a769086faf5c2bb6edb0fafa059df02d0971cf2d52b690f` | `index.js.map` |
| `src/bm25.ts` | 28,377 | `742f4bc2aa0bca8282bd7a2bb250537c349e0e3cdc2fa2bb4117e0d958968379` | `index.js.map` |
| `src/tools.ts` | 69,421 | `2458377084e5232aabd7b53a6940b029a3c659ab5823b436c18cbf9b85c148d5` | `index.js.map` |
| `src/reflect.ts` | 6,081 | `7aa8935da533f4e86f678d023d2de4d9d1b6efb30e1f55811e292e4fffe7f0b2` | `index.js.map` |
| `src/source.ts` | 4,164 | `5fefca37c2a06af137abfc2e63168ef3530cb2e52dc41a1b943341c0262228bb` | `index.js.map` + `client.js.map` |
| `src/inherited-tasks.ts` | 7,550 | `e2f57af3d26eaa854471dd0cce5e4f1837320809482b4d4b29d8f9ee3f0a7fcb` | `index.js.map` |
| `src/migrate.ts` | 5,415 | `1e9c67426aff1a6a85170792b475861ed1e1a69ef38ea4fa7c32e52750722af7` | `index.js.map` |
| `src/reflect-mask.ts` | 16,532 | `cea50769f0603f4a8b65b90d4fe170793f63077aad0afac33f2e79a0a4426a62` | `index.js.map` |
| `src/auth-gate.ts` | 9,752 | `c0103a8266363b80317791709aa1d0c5e00138316973abafa0645afe9bf0a35d` | `index.js.map` |
| `src/dream-signal.ts` | 11,806 | `90c549314d9f79d6689394098e790ae4292031b318a2cb1df7f8fe05bbc7d949` | `index.js.map` |
| `src/client.ts` | 61,655 | `5f22a0f25e73b3fb774810c47a35fa6bc760741e6346e0068103a04db5fe3cfe` | `client.js.map` |
| `src/i18n/en.ts` | 13,406 | `d0bebc29b1373ca09dffb3c6d8ecab8a4fa42e6cb132cd0a9a428d1d565ca581` | `client.js.map` |
| `src/i18n/zh.ts` | 12,026 | `b7933cb047670c938b80f3e60b101ba661e8f91a738777a5feafb07fe06b478c` | `client.js.map` |
| `src/i18n/pt-br.ts` | 14,207 | `f77137d44e5b8de4d896afc986d953389f1ddbe29468bffecbbad3ec1dab7c2d` | `client.js.map` |
| `src/i18n/core.ts` | 16,072 | `a60fe4b58c7c596040fb53f934ea2986b0befbf5fadd342fd5545d230477e3a3` | `client.js.map` |
| `src/i18n/keys.ts` | 5,398 | `b70de90dd0808445afc19466f6a2e7d7f8bcd4f71a56540718b0cebfd0bd6cb4` | `client.js.map` |
| `src/client-fold.ts` | 27,473 | `3ee2cb8ec0624b2b5cf6093263749eb90ab075974d8f329c87d8ccc739b2cf19` | `client.js.map` |
| `src/client-delegate-vanish.ts` | 10,332 | `13ba5cc06ccba9b308d69bf77f1fa22bc911b5dd9a28111ac82a2340546f5f3a` | `client.js.map` |
| `src/client-dream-events.ts` | 7,284 | `5fe2d86870a2f374ce3063d5d3336bf17442f7a254bc4b2bc003cd5c3e1a96d0` | `client.js.map` |
| `src/client-conversation-dom.ts` | 862 | `a7694599487556ae1920945c85b907905974fb87e21f22aad3b9a41f67469874` | `client.js.map` |
| `src/client-delegate-notice.ts` | 20,304 | `dec8b16a774c0ee0b088e8e7b1b32cde01a037c6c4abd56ae923da8f82d2e627` | `client.js.map` |
| `src/client-fold-observer.ts` | 4,557 | `2d00ba14f64e903ca7123f7f33ee3e2801745205933cc898b17e162b7dc66187` | `client.js.map` |
| `src/client-dream-icon.ts` | 21,830 | `7b8e8b4310191be6bdfa371c791a3cd5acd4199aaf9f53cb542b6eb8b00a29cf` | `client.js.map` |
| `src/client-participation-menu.ts` | 15,833 | `d71115559a8b34c9895390eccf2be9831648ec64f34dd234a45acbe2dd714b9b` | `client.js.map` |
| `src/client-memory-scope.ts` | 9,266 | `388105c33444b973af824a7f96205b463917165f7384964642e1c97155d03677` | `client.js.map` |
| `src/client-i18n-replay.ts` | 2,191 | `ce28dc4ddc29b678d8027c917cc4d715d393536efa361772f008c54286406067` | `client.js.map` |
| `src/client-dream-skip.ts` | 20,021 | `c7ee9d0f823c08cd3db14f3c87d533bed32db8d3d9c16f50dd8be1acd84096b6` | `client.js.map` |
| `src/client-menu-dream.ts` | 8,319 | `29f6973ec80b87abf6777b49ed3a04de068998fd6b626dff228b9498107c8d09` | `client.js.map` |
| `src/client-trust-menu.ts` | 10,867 | `f3e2fa86cfef9a701bb4d1a88fc85192da77cb08be2ed38571008ed3b61d1106` | `client.js.map` |
| `src/settings-page.ts` | 61,201 | `33b2061b78113a589fff43597dd222007a5705f12cef69aa7583890f3fd699d6` | `client.js.map` |
| `src/client-model-catalog.ts` | 8,238 | `bfa33ca83ac77be999cb77b813cae112d424d1a7bfda1d30c03f803445ac1d58` | `client.js.map` |

`SOURCE-MANIFEST.sha256` 共 40 行，格式 `<sha256>  <相对路径>`，可用 `sha256sum -c` 或等价脚本校验。

## 7. 未取得与已知缺口

- 未取得上游 git 历史、提交哈希、tag、npm 发布签名或 registry 证明；仓库 URL 仅为包内声明。
- 包内不含构建脚本 `build.mjs`、测试文件（`test.mjs`、`tests/**`、`scripts/**`）与 devDependencies 安装内容；`package.json` 的 `build`/`test`/`check-lang` 脚本在本基线无法直接运行（对应文件缺失）。
- 未复制 `node_modules`，未安装依赖；未联网。
- 还原的 40 个源文件只覆盖 map 中列出的模块；`lib/prompts/**/*.md` 等静态资源是单独分发的文件，不在 map 的 `sourcesContent` 中。未验证源码可重建出字节一致的 `lib/*.js`。
- 本基线未做业务代码修改；未执行任何构建、测试或插件加载。

## 8. 安全与风险备注

- 对 40 个还原源文件做了启发式凭据字面量扫描（私钥头、`sk-*`、`ghp_*`、`AKIA*`、`xox*-`、`AIza*`、JWT、长 `Bearer`）：0 命中。该扫描是启发式，不等同于证明无敏感信息。另发现 2 处用户主目录形态的注释/示例文本（`src/index.ts:427`、`src/home-dir.ts:8`），均为通用示例与 `os.homedir()` 说明，不是凭据；本文不复制其内容。
- 还原源码行尾：34 个文件为 CRLF、6 个文件为 LF，均保持原样，无 BOM。
- 许可证为 `MIT + NO CLAUDE License (MITNC-1.0)`，含附加使用条款；fork 与后续再分发须保留 `LICENSE` 原文并遵守，详细条款以 `LICENSE` 为准。
