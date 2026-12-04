# autochangelog — 协作规范

> 本文件是给人读的协作规范：构建、测试、提交信息、工单台账与发版。项目级 Agent 规则（版本线隔离、
> 必须用当前目录编译的新版二进制等）在 [AGENTS.md](AGENTS.md)，两处冲突时以更严格的一条为准。

## 1. 项目定位

Go 编写的 changelog 生成工具：从 git 历史与 tag 推导版本、更新各语言清单文件、生成 `CHANGELOG.md`。
单二进制分发，无运行时外部依赖。

版本号只由 git tag 决定；`CHANGELOG.md` 由工具自身生成，**不手工编辑**。

## 2. 环境与常用命令

| 目的 | 命令 |
| --- | --- |
| 构建 | `go build -o autochangelog.exe .` |
| 单元测试 | `go test ./...` |
| 格式化 / 静态检查 | `gofmt -l .`、`go vet ./...` |
| 生成 changelog（增量发版） | `.\autochangelog.exe` |
| 刷新重建（版本与 tag 不变，仅重写 CHANGELOG） | `.\autochangelog.exe --refresh` |
| 第三方许可证声明 | `go run ./tools/noticegen` |
| 依赖版本号一致性 | `go mod tidy`（提交前确认 `go.sum` 无意外变化） |

**生成 changelog 必须用当前目录编译出来的 `.\autochangelog.exe`**，禁止调用 PATH 里的旧版工具。

## 3. 代码组织

| 文件 | 职责 |
| --- | --- |
| `main.go` | 命令行入口与流程编排 |
| `versions.go` | 版本号解析、比较与递增 |
| `version_updater.go` | 版本文件更新的公共逻辑 |
| `version_updater_cargo.go` / `_maven.go` / `_zig.go` | 各技术栈清单文件的读写（Rust / Java / Zig） |
| `template.go` | `CHANGELOG.md` 模板渲染 |
| `license_notice.go` | 许可证声明相关处理 |
| `utils.go` | 通用辅助 |

- 新增一种技术栈：在 `version_updater_<lang>.go` 里实现，**同时补同名 `_test.go`**，并在 README 的语言表补一行。
- 版本线隔离：`1.0.x`～`1.4.x` 各自独立发展，低版本线封版后只接受 CVE/安全修复；新功能只进当前主线。
- 不改动 `third_party/` 下的生成物（由 `tools/noticegen` 产出）。

## 4. 提交信息

- **必须使用中文**；主题模板 `type[language]:summary`，`type` 取 `feat` / `fix` / `refactor` / `perf` /
  `docs` / `test` / `chore`，`language` 取 `go` / `multi`。
- 正文空一行后以 `- ` 分条，**首条写工单号**（`- 工单：<工单号>`，建单返回的 id 原样照抄）。
- 不得包含版本号、Git tag、发布信息，也不得带 `Co-authored-by` 或 AI 署名尾注。
- Windows 下中文提交信息走文件：写 `.git/commit-msg.tmp`（UTF-8）后 `git commit -F .git/commit-msg.tmp`。
- 未明确要求时不主动提交；用户说「提交」才 `git add` + `git commit`。

## 5. 工单与台账

每项任务先在 Codeberg（`quant1x/auto-changelog`）建一张 Issue，再动代码。

**标题模板** `type[scope]:一句话`（半角冒号）：`type` 取 `特性` / `缺陷` / `任务` / `文档`；`scope` 取
`parser` / `template` / `updater` / `docs` / `ci`。例：`任务[updater]:支持 zig build.zig.zon 的版本写入`。

**正文四段**：背景（现状与触发点）/ 需求（要什么，含边界与失败约定）/ 不在本次范围 / 验收（命令与可观察
结果；空着等于没定义完成）。

**`docs/issues/<工单号>-<标题>.md` 是本地台账**：本地是源，平台上的 issue 是它的镜像，随代码一起提交。

- **命名**：编号原样放最前、不补零；其后接标题原文。非法字符 `\ / : * ? " < > |` 与半角括号换成 `-`，
  连续 `-` 合并，去掉结尾的 `-`、空格与点。
- **编号由建单接口返回**：本地不预分配、不猜、不递推；起草阶段一律用 `docs/issues/draft-<slug>.md`。
- **文件结构**：标题 → 属性表（状态 / 标签 / 里程碑 / 创建 / 关闭 / 链接）→ `## 正文` → `## 评论（N）`，
  评论按时间追加、不删旧条。

五步，多轮调整重复 3→4→5：

| 步 | 做什么 | 落点 |
| --- | --- | --- |
| 1 | 建本地台账：按正文四段起草 | `docs/issues/draft-<slug>.md` |
| 2 | 建 issue：`labs-git-issue create --title … --body-file`；拿返回值把草稿改名为 `<工单号>-<标题>.md`，属性表填编号、链接与创建时间，索引补一行 | 平台 + 台账 |
| 3 | 实现 | 代码 |
| 4 | 补台账：正文直接改文件，新评论追加到 `## 评论` 之下 | 台账 |
| 5 | 同步平台：正文 `edit --body-file`，评论 `comment --body`，台账属性表与索引同步状态 | 平台 |

- **台账是源**：改口径先改台账、再同步，不直接在网页上改平台内容。
- **不从平台导入**：导出不是常规步骤（它整份覆盖台账），只在补回从未手改的历史单时用。
- 台账与索引随当次改动一起提交；索引写在 `docs/issues/README.md`，该目录首次建单时创建。

工具是 `labs-git-issue`（不传 `--host` / `--repo`，按 `origin` 自动识别）；令牌走环境变量
`CODEBERG_TOKEN`，不进命令行参数。

## 6. 发版

1. 确认当前分支正确（低版本线的 tag 不得打在高版本线上，反之亦然）。
2. `go build -o autochangelog.exe .` 后运行 `.\autochangelog.exe`，由工具递增版本、打 tag、写 `CHANGELOG.md`。
3. 生成结果随代码一起提交；不手工编辑 `CHANGELOG.md`，不手工改 `Cargo.toml` / `pom.xml` / `build.zig.zon`
   里的版本号（这些由工具处理）。

## 7. 工作准则

- 改前先读：`AGENTS.md`、本文件、`README.md`，再看相关源码与用例。
- 一次改动只解决一件事；顺手发现的问题记进 Issue，不塞进同一个提交。
- 注释只说实现（是什么、怎么做），变更叙事写进提交信息。
- 交付前自查：`go build ./...`、`go test ./...`、`gofmt -l .`、`go vet ./...` 全过，文档与代码同批。
