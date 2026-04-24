---
name: pr-reviewer
description: "Review GitHub PR：用 Opus 审查 PR diff，直接在 GitHub 上留 review comment。手动触发。"
trigger: "用户说'review 一下 PR #XX'或'看看这个 PR'"
---

# PR Reviewer

用 Claude Opus 审查 GitHub PR，将结果作为 GitHub PR review comment 提交。

## 流程

### Step 1: 获取 PR 信息

```bash
cd <repo_path>
gh pr view <PR_NUMBER> --json title,body,baseRefName,headRefName,files
gh pr diff <PR_NUMBER>
```

确认 diff 大小。如果超过 2000 行，提醒用户考虑拆分 review。

### Step 2: 用 Opus 审查

将 diff 通过 claude --print 审查。

**Review prompt：**

```
你是一个严格的代码审查员。审查以下 GitHub PR diff。

PR 标题: {title}
PR 描述: {body}
Base: {base} ← Head: {head}

审查要求：

1. **Summary**: 一句话总结这个 PR 做了什么

2. **Risk Items**: 逐条列出问题，每条标注：
   - 🔴 HIGH: bug、数据丢失、安全漏洞、破坏性变更
   - 🟡 MEDIUM: 边界情况、缺少测试、代码质量问题
   - 🟢 LOW: 风格建议、小优化
   - ❓ QUESTION: 不确定意图，需要作者澄清

   对于具体代码问题，指明文件路径和行号，以便定位。

3. **Verdict**:
   - ✅ APPROVE — 无中高风险，可以合并
   - 🔄 REQUEST_CHANGES — 有中高风险需修复
   - 💬 COMMENT — 有疑问需作者澄清，无阻塞性问题

不要报告 import 排序、空行数量等纯格式问题（这些应该由 linter 处理）。
关注逻辑正确性、安全性、边界情况、向后兼容性。
所有输出必须用英文。
```

### Step 2.5: Hermes 复核与最小验证（按风险分层，不默认双重重审）

Opus 是主审查员，但 Hermes 不应对所有 PR 都做一遍完整 second review。按 PR 风险分层：

#### A. 小型低风险 PR
满足大部分特征时，**不要做完整 double check**：
- diff 很小（经验阈值：约 ≤ 80 行、≤ 3 files）
- 变更是 copy/UI display-only/简单映射/注释/docs
- 不涉及 payments、billing、auth、permissions、deploy/CI、schema/codegen、数据写入路径
- 没有新的 public API / shared abstraction

此时流程：
- 由 Opus 输出主 review
- Hermes 只做轻量 sanity check（确认 PR 元信息、作者/self-review 限制、diff 没被截断）
- **不强制** 再跑一整轮本地验证，也不重做一遍完整审查
- 只有当 Opus 提出 blocking finding，或 Hermes 嗅到明显风险时，才追加 spot-check / targeted validation

#### B. 中等风险 PR
- Opus 输出主 review
- Hermes 复核 Opus 提到的关键 finding，并对可能 blocking 的点做最小验证
- 不要求把整个 PR 从头再审一遍，但要验证会影响 verdict 的证据链

#### C. 高风险 PR
出现以下任一项时，必须做 Hermes 最小验证，必要时补本地复查：
- payments / billing / auth / permissions / secrets / security boundary
- deploy / CI / build gating / codegen / migrations / data model
- 跨模块重构、共享基础设施、删除大量文件
- Opus 提出 REQUEST_CHANGES / HIGH risk finding
- 用户明确要求严格模式 / 深度 review

此时：
- 自己再读变更文件和直接相关依赖链，避免把未验证的猜测发到 PR
- 对可能 blocking 的 finding，优先做最小本地验证（例如 targeted test、`pnpm check`、codegen、typecheck、`git grep`）
- 如果 Opus 说 APPROVE，但 Hermes 本地验证发现真实问题，以 Hermes 最终 verdict 为准
- 如果 Opus 提了问题，但本地验证证明是 false positive，就降级成 note / question 或不发

总原则：
- **默认不要为了“严谨”而机械地双重审查小 PR**
- 只把额外验证花在会改变 verdict 的地方
- 最终发到 GitHub 的 review body 可以是纯 Opus 结果，也可以是 **Opus judgment + Hermes local verification**；取决于风险分层，而不是固定模板
### Step 3: Dry-run 判断

如果用户说了 "dry-run"、"dry run"、"先给我看看"、"别提交" 等，进入 dry-run 模式。

**Dry-run 模式：**
- 不调用 `gh pr review`，不在 GitHub 上留任何 comment
- 将完整 review 结果（Summary + Risk Items + Verdict）直接作为消息发送给用户
- 用户看完后可以决定：
  - "提交吧" → 执行 Step 3b 提交到 GitHub
  - "改一下 XX 再提交" → 修改后提交
  - 不提交 → 结束

**正常模式（非 dry-run）：** 直接执行 Step 3b。

### Step 3b: 提交 GitHub Review

根据 Verdict 选择 review event：

- ✅ APPROVE → `gh pr review <N> --approve --body "<review>"`
- 🔄 REQUEST_CHANGES → `gh pr review <N> --request-changes --body "<review>"`
- 💬 COMMENT → `gh pr review <N> --comment --body "<review>"`

Review body 格式：

```
## 🤖 Opus Code Review

### Summary
{summary}

### Risk Items
{risk_items}

### Verdict: {verdict}

---
*Automated review by Claude Opus 4.6*
```

### Step 4: Auto-merge on APPROVE

当 Verdict 为 ✅ APPROVE 时：
1. 等待 CI 通过：`gh pr checks <N> --watch`
2. CI 全绿后自动合并：`gh pr merge <N> --squash --delete-branch`
3. 如果 PR body 里有 `Closes #XX` 或 `Fixes #XX`，GitHub 会自动关联关闭 issue
4. 如果没有自动关联但 PR 明确是为某个 issue 做的，手动关闭：`gh issue close <XX>`
5. 通知用户合并完成

当 Verdict 不是 APPROVE 时，只通知用户 review 结果，不自动合并。

## Pitfalls

1. **diff 太大时分批** — 超过 2000 行的 PR 建议按文件分组审查，最后汇总
2. **不要 approve 自己的 PR** — 如果 PR 是用户自己提的，只用 COMMENT 模式
3. **生成文件跳过** — generated/、*.lock、openapi.json 等生成文件不要 review
4. **gh auth** — 确认当前 gh 登录的账户有 review 权限
5. **review body 长度** — GitHub review comment 有字数限制，如果太长需要截断
6. **Round 2+ review** — 当用户要求 re-review 时，先对比上轮 findings 的修复状态（已修/缓解/未修），做成表格，再看有没有新增问题。不要重复已修复的 findings。
7. **大 diff 拆分策略** — 排除 lock 文件、.dev/、生成文件后，按 backend/frontend 分两批审查，最后汇总 findings
8. **gh pr diff / files API 限制** — 大 PR 可能直接报 406（例如超过 300 files）或 diff 被截断。先 `gh pr view --json baseRefName,headRefName,files,author,...` 拿元信息，再在本地仓库里 `git fetch origin <base> <head>`，用 `git diff origin/<base>...origin/<head>` 获取完整 diff；必要时用 pathspec 排除整棵删除目录（如 `:(exclude)public_ui/**`）来降噪。
9. **先本地验证再评论** — 如果 review 发现的是“会坏 CI / codegen / tests”的问题，优先本地跑最小验证命令再写进 review（例如单测文件、`pnpm ... codegen`、`make ...`）。只把已验证的问题作为 blocking finding 发到 GitHub，未验证的降级成 question 或不发。
10. **作者是当前 gh 账号时** — 即使 Verdict 是 REQUEST_CHANGES，也要用 `gh pr review --comment` 提交，并在 review body 里明确写 `Verdict: REQUEST_CHANGES`，避免 GitHub 因 self-review 限制拒绝。若实际判断是可合并，也用 comment body 明确写 `Verdict: APPROVE`，不要尝试 `--approve`。
11. **全量 checks 红但与本 PR 无关时，降级为 validation note** — 本地验证时若 `pnpm check` / `typecheck` / CI lane 失败，先用 `git diff --name-only origin/<base>...HEAD -- <suspect paths>` 判断失败文件是否在本 PR 里。若失败都来自未修改的 baseline 文件，不要把它们写成 PR finding；改为在 review body 里单独注明“broader checks are currently failing on untouched files”，并尽量补做 touched files 的最小验证（如对改动文件跑 targeted eslint / tests）。
12. **`git diff --exit-code` 不会报告未跟踪文件** — 当 review 关注 codegen / sync-check / 生成物是否“已提交”时，不能只看 `git diff --exit-code -- <path>`；未跟踪生成文件会被静默忽略并返回 0。要额外用 `git ls-files <path>`、`git status --short <path>` 或显式 `test -f` / `git add --intent-to-add` 验证文件是否真正存在且被 Git 跟踪。这个坑在 OpenAPI 生成物 review 里很常见。
13. **Round 2/3 先看增量提交，不重审整棵大删改** — 对已经审过的大 PR，先记录上轮审查时的 head SHA，再用 `git diff <old_reviewed_sha>..<new_head_sha>` 和 `git diff --stat` 看这次新增提交到底改了什么。先给出“上轮 findings 状态：fixed / partially_fixed / not_fixed”，只对新增或仍未修复的问题发声，避免重复噪音。
14. **用户明确 defer 的 finding 要单独标记** — 如果用户说某个上轮问题“先搁置 / 后续处理 / 不要这轮再卡”，复审时把它标成 `deferred`，在 review body 里明确写出“deferred per team decision”，并且除非新提交把它变得更糟，否则不要重复作为 blocking finding 提出。若其余 actionable findings 都已修复且增量 diff 无新问题，可以正常给 `APPROVE`。
15. **frontend worktree 验证先确认 package root，不要默认在 monorepo 根目录跑 pnpm** — 有些前端目录（例如 `infer-monorepo/world-router/`）自带独立 `package.json` 和 `pnpm-lock.yaml`，但仓库根目录没有 `package.json`/workspace 清单。在这种仓库里，用临时 worktree 做 review 时如果直接在 repo root 跑 `pnpm install` 会报 `ERR_PNPM_NO_PKG_MANIFEST`，属于无关噪音。先用 `search_files`/`test -f` 确认 package root，再在真正的 frontend 子目录执行 `pnpm install --frozen-lockfile && pnpm check` 和 targeted tests。
16. **self-review 追加评论时明确 supersede 上一条同 commit review** — 当当前 gh 账号就是 PR 作者、只能用 `gh pr review --comment` 留 review，而且同一 commit 上你已经留过一条早先 comment review 时，新评论里要显式写 `This comment supersedes my earlier same-commit review/comment.`，避免读者误以为两个 verdict 同时有效。
17. **前端价格/额度文案改动要核对后端结算逻辑** — 如果 PR 改的是“显示给用户的金额 / credits received / fee disclosure / pricing copy”，不要只审 UI diff。顺手追到实际下单与结算路径，确认：
    - 前端触发的真实 API / create-order 流程还是不是同一条支付路径
    - 后端默认费率 / 配置值是否同步修改（例如 `0.05` 这类默认值）
    - 订单 metadata 是否仍写入旧 fee / multiplier
    - webhook / settlement / crediting 逻辑是否仍按旧公式扣费
   如果 UI 已显示“全额到账”但后端仍按旧费率结算，这是高优先级 correctness + trust issue，应该直接作为 blocking finding 提出。
15. **生成物-only 更新的复审策略** — 如果增量提交只改 `generated/*`、`*.d.ts`、lockfile 等生成物，默认不要重新发散到源代码层面挑新问题。优先验证：
    - 生成物文件现在是否被 Git 跟踪（`git ls-files`）
    - 相关 codegen 命令是否成功（例如 `pnpm ... codegen`）
    - 重新生成后工作树是否干净（`git diff --exit-code -- <generated paths>`）
   若以上都通过，且没有新的实质问题，可以在 COMMENT 模式下给出 `Verdict: APPROVE`。
17. **Trace dependency chains before flagging** — When reviewing code that calls other modules (e.g., a sink, store, or claims model), do NOT flag potential issues without first inspecting the called code. Examples: check `BillingWriteEventStore.enqueue()` for built-in idempotency before flagging non-atomic enqueue+mark; check `InferSessionClaims` for `iat: int` before flagging `claims.iat` might be None; check `ApiSettings.model_config` for `env_prefix` before flagging env var name mismatch. Use `search_files` + `read_file` to verify. This prevents false findings that waste author time.
18. **Check existing conventions before flagging inconsistency** — Before flagging a pattern as wrong (e.g., migration uses `TIMESTAMPTZ` but Prisma schema uses `DateTime`), check if the same pattern exists elsewhere in the codebase (other tables, other migrations). If it's a pre-existing convention, downgrade the finding to LOW/informational or drop it entirely. Command: `grep -n <pattern> <similar_files>`. This was crucial in PR #234 where `TIMESTAMPTZ` + `DateTime` was the existing convention for all timestamp columns in the same table.
19. **For CI/workflow PRs, enumerate what's NOT covered** — When reviewing path filters, build configs, or conditional job triggers, don't just verify the covered paths — explicitly list what falls through the gaps. Build the complement: "these file patterns match no filter." For `dorny/paths-filter`, check CI infra files (`.github/**`, `Makefile`, `.pre-commit-config.yaml`), cross-cutting configs, and subdirectories that don't fit the main categories. Also check: do renamed/removed job names break branch protection rules?
20. **For SQL/query changes, verify column types from schema** — Don't trust the PR description about column types. Check Prisma schema (`@db.Timestamptz` vs bare `DateTime`), actual migration SQL, and PostgreSQL semantics. For timestamp/timezone bugs, trace the full chain: API endpoint parameter types → Python datetime (tz-aware vs naive) → asyncpg serialization → PG cast (`::timestamp` vs `::timestamptz`) → column type → comparison semantics.
21. **删文件的 PR 要追查 stale cross-references** — 当 PR 删除或重命名文件时，用 `git grep` 在 head ref 上搜索被删文件的路径（包括 `.py`、`.md`、`.ts`、`.sh`、`.yaml` 等），找出仍然引用已删路径的文件。常见藏身处：Python 错误消息里的 doc 路径（如 `"See docs/architecture/xxx.md"`）、其他 AGENTS.md/CLAUDE.md 里的 backtick-quoted 路径（不是 markdown 链接，link checker 不会捕获）、CI 脚本里的 path 列表。这些不会被 linter 或 link checker 发现，必须手动 grep。命令示例：`git grep -l "docs/architecture/old-file" origin/<head> -- '*.md' '*.py' '*.ts' '*.sh' '*.yaml' '*.yml'`
22. **`gh pr diff` 用 merge-base 而非当前 base 分支** — 当 base 分支在 PR 创建后有大量新提交时，`gh pr diff` 和 `git diff base...head` 只显示相对于 merge-base 的变更，不反映 base 上的新增代码。这会导致困惑：PR 分支文件内容和 base 分支差异巨大，但 diff 只显示一行改动。遇到文件行数/内容与 diff 不匹配时，用 `git merge-base origin/<base> origin/<head>` 找到真正的共同祖先，再用 `git show <merge-base>:<file>` 确认 PR 的实际变更基础。同时注意：base 上新增的代码不在 diff 里，合并时可能产生冲突或语义冲突。
23. **删除为主的 PR 仍需对存活改动文件跑 formatter** — 当 PR 大量删文件但仍修改了存活文件（如清理 imports/exports），在给 APPROVE 前必须对这些存活文件跑 `prettier --check`（前端）或 `ruff format --check`（后端）。删除文件本身不会触发格式问题，但删除 import 后的残留文件可能因空行、trailing comma 等变化而不再符合 formatter 规则。这在 PR #194 中实际发生：`fixtures.ts` 删除了 imports 和 exports 后未跑 prettier，导致 Frontend Checks 和 Pre-commit Checks 双双失败。最小验证命令：`cd world-router && npx prettier --check <touched_surviving_files>`。
24. **“省内存/延迟加载”PR 要追 startup side effects，不只看 import 图** — 当 PR 把重量级模块（如 LiteLLM）从启动路径移到 lazy import / conditional embed 时，不要只验证“`sys.modules` 里没它了”或 RSS 下降。必须顺着依赖链检查：之前 startup 是否顺手初始化了全局变量 / singleton / hooks（例如 `proxy_server.prisma_client`、`master_key`、`general_settings`），而控制面代码是否仍在运行时依赖这些副作用。重点 grep：`getattr(proxy_server, ...)`、从被 lazy 化模块读取 module-level globals、以及 third-party endpoint 内部再 import `proxy_server` 的地方。必要时做最小复现：在目标 deploy mode 下创建 app，然后直接调用关键函数（如 `ensure_local_auth_subject()` / auth helper）验证是否出现“client not initialized”这类运行时错误。这个模式在 PR #246 抓到过：CONTROL mode 去掉 LiteLLM embedding 后，auth/provisioning 仍依赖 LiteLLM startup 初始化 `proxy_server.prisma_client`，导致核心链路回归。
25. **审 LiteLLM patch/patch-set PR 时，直接验证 patch 文件可 apply，不要只看 ensure 脚本通过** — 如果 PR 改的是 `scripts/patches/litellm/*.patch` 或 patch orchestration 脚本，必须额外对被修改的 patch 文件本身跑一次 `git apply --check`（最好在 LiteLLM submodule 的干净 worktree 上）。原因：`scripts/ci/ensure-litellm-submodule.sh` 会把 forward+reverse 都失败的 patch 记入 `DEFERRED_PATCH_FAILURES`，再用“同一套 patch 列表”构造 expected tree 做 whole-tree compare；若 actual 和 expected 都同样跳过了一个 corrupt patch，脚本仍可能通过，导致补丁静默失效。审查这类 PR 时至少验证两件事：1) base 分支旧 patch 是否真的 `git apply --check` 失败；2) PR 内新 patch 是否能在干净 upstream 上 `git apply --check` 通过。这个模式在 PR #256 抓到过：一个 unified diff hunk header 的 `+8400,10`/`+8400,11` off-by-one 会让 patch corrupt，但 ensure 脚本此前可能静默放过。
26. **价格/成本表 PR 要核对“official / conservative”文案是否和真实来源一致** — 如果 PR 改的是 `OFFICIAL_PRICES`、pricing table、`saved_usd`、或任何面向用户的“官方价格 / 节省金额”文案，不要只看数值能不能算通。必须额外核对：
    - 价格来源是不是官方页面 / 官方文档，而不是 OpenRouter、Artificial Analysis、TokenCost 这类二级聚合源
    - PR 里写的 “cheapest published tier / official list price / conservative” 是否真的成立
    - 若供应商按 region / deployment mode 分层定价（如 Alibaba Model Studio 的 International / Global / Mainland），PR 选的是哪一档，是否在代码注释和 PR 描述里写清楚
   如果用户可见文案声称 “official list prices” 或 “conservative lower bound”，但硬编码值既不是官方发布价、也不是最便宜官方 tier，这是 correctness + trust 问题，应该直接提 blocking finding。必要时用 `curl`/`browser` 抓官方 pricing page 正文，不要只引用 repo 内的二手 price map。这个模式在 PR #276 抓到过：`qwen3.5-plus` 的硬编码价与 Alibaba 官方页面的 Global 最低 published tier 不一致，导致 Saved USD tile 的“official / conservative”表述不成立。
27. **如果团队决定“不改数字，只改表述”作为修复路径，要把 claim 清干净，不只改 UI 一行文案** — 对 pricing/savings PR，若 blocking finding 来自“价格来源/下界表述不成立”，可接受的修复不一定是改数值；有时团队会选择保留当前 price table、仅把 feature 降级为“reference pricing / estimate”。这时复审或代修时要一起检查并同步修改：
    - 用户可见文案（tile note、tooltip、help copy）
    - 源码头注释 / JSDoc / docstring 中的 `official`, `retail`, `conservative`, `cheapest tier` 等描述
    - 运行时 metadata / telemetry 中会被下游读取或长期存储的 provenance 字段（例如 `basis: official_api_price`）
    - 对应测试断言与注释
   不要只改一处 UI copy，否则代码注释、API metadata、测试名仍在重复旧 claim，系统语义依旧不一致。这个模式也出现在 PR #276：最终修复采用 wording-only 路线，改成 `reference pricing` / `pricing_reference`，同时保持数值不变。
28. **审 monorepo deploy-gating / ignored-build-step PR 时，先证明“哪些路径真正影响构建”，再找 coverage gap** — 当 PR 引入 Vercel `ignoreCommand`、GitHub path filter、或其他“按目录跳过构建”的 gating 逻辑时，不要看到目录外文件就自动判定为漏网。必须先核对真实 build inputs：
    - 项目自己的 `package.json` scripts（实际 Vercel `buildCommand` 会不会跑 codegen / 读取上级目录文件）
    - lockfile 位置（是每项目各自 `pnpm-lock.yaml`，还是 repo root `pnpm-workspace.yaml` / shared lock）
    - 是否存在 `workspace:` 依赖、共享 package、根级 tsconfig / turbo / .npmrc / env file / generated artifacts
    - `vercel.json` / dashboard 配置里实际的 rootDirectory、buildCommand、installCommand
   只有当某个目录外路径真的会改变最终 deploy artifact，却不在 gating 覆盖范围内，才能提 blocking finding。否则容易把“代码生成输入”和“已提交的生成产物”混为一谈，产生 false positive。这个模式在 PR #290 用到过：最初怀疑 `generated/openapi/` 变化会漏触发 `world-router` rebuild，但核对后发现 Vercel 构建只消费已提交的 `world-router/src/generated/infer-api.d.ts`，没有 root workspace 依赖，因此按项目目录 gating 是成立的。
