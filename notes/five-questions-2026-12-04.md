# 五问：review-workflow（2026-12-04）<!-- 来源: 本轮产物命名 `review-workflow/notes/five-questions-2026-12-04.md` -->

题面唯一载体：`.agent-memory/prompts/five-questions.md`（来源: 文件头与「五条」节 `.agent-memory/prompts/five-questions.md:1-46`）。
底物：`review-workflow/`；`git -C review-workflow rev-parse HEAD` → `1caff752ac3b486fab6b7316988d5814e818e7dc`（来源: 命令输出）；`git -C review-workflow log -1 --oneline` → `1caff75 chore(lint,hygiene): 清理未用导入/无占位 f-string（ruff F401/F541）+ 修 F821/F811 真缺陷；补 .gitattributes/.editorconfig/dependabot`（来源: 命令输出）；`git -C review-workflow status --porcelain` 无输出（来源: 命令输出，落盘前基线）。
机器层基线：`.agent-memory/five-questions/review-workflow.md` 标 `auto`，并写明 Q1 未测量、Q4/Q5 未做（来源: `.agent-memory/five-questions/review-workflow.md:3-24`）。本轮只审不改：不修改源码/数据/配置、不 commit/push；唯一新增是本报告与登记记录（来源: 用户指令 `m00001` 与下文 verifier 的 `git status`）。

## verifier（命令原文 + 关键输出原文）<!-- 来源: 本轮实跑，逐行附命令或路径 -->

- `python3 scripts/resource-guard.py --check` → `EXIT=1`（预期；来源: 命令输出 `RC=1`）。据此重活全部 `nice -n 10`，单命令 `timeout ≤120s`（来源: 本轮执行方式与用户指令 `m00001`）。
- `timeout 120 nice -n 10 /usr/bin/time -f 'WALL=%e USER=%U SYS=%S MAXRSS=%MKB' make -C review-workflow eval` → `run_review selftest: OK`；`WALL=1.62 USER=2.75 SYS=0.22 MAXRSS=140148KB`；`RC=0`（来源: 命令输出）。输出同时含 `SyntaxWarning: invalid escape sequence '\c'`，位置 `scripts/citation_check.py:2`（来源: 命令输出）。
- `timeout 120 nice -n 10 bash -c 'cd review-workflow && /usr/bin/time -f "PROFILE_WALL=%e MAXRSS=%MKB" python3 -m cProfile -o /tmp/review_workflow_selftest.prof scripts/run_review.py --selftest ...'` → `PROFILE_WALL=8.63 MAXRSS=149352KB`，`PROFILE_RC=0`（来源: 命令输出）；`pstats.Stats('/tmp/review_workflow_selftest.prof')` → `2306000 function calls ... in 8.416 seconds`，`scripts/stats_recompute.py:1(<module>)` 累计 `7.420 s`，`scipy/stats/__init__.py:1(<module>)` 累计 `7.000 s`（来源: 命令输出）。
- `/usr/bin/time -f 'WALL=%e USER=%U SYS=%S MAXRSS=%MKB' python3 -c "pass"` → `WALL=0.02 USER=0.02 SYS=0.00 MAXRSS=12384KB`；`/usr/bin/time -f 'WALL=%e USER=%U SYS=%S MAXRSS=%MKB' python3 -c "import scipy.stats"` → `WALL=0.77 USER=2.89 SYS=0.09 MAXRSS=97804KB`（来源: 命令输出）。
- `find review-workflow -type f -name '*.py' -not -path '*/.git/*' -not -path '*/__pycache__/*' -print0 | xargs -0 wc -l | tail -1` → `10303 total`（来源: 命令输出）；JS `45 review-workflow/templates/echarts.min.js`、SH `31 review-workflow/scripts/run_s5_chain.sh`（来源: 同上 `wc -l` 命令输出）。
- `python3 /tmp/gsm8k_dead_scan3.py review-workflow scripts examples` → `DIRS=examples,scripts FILES=54 DEFS=290 ZERO_NAME_USE=4`，命中 `scripts/opencode_shim.py:123`、`:143`、`:153`、`scripts/run_review.py:678`（来源: 命令输出）。
- `find review-workflow -type f \( -name 'test_*.py' -o -name '*_test.py' -o -path '*/tests/*' \) ...` → 无输出（来源: 命令输出）；`review-workflow/Makefile:8` → `python3 scripts/run_review.py --selftest`（来源: 文件路径）。
- `find review-workflow/.github/workflows -maxdepth 1 -type f -printf '%f\n'` → `publish.yml/packaging.yml/sast.yml/checks.yml/pr-checks.yml`（来源: 命令输出）；`review-workflow/.github/workflows/checks.yml:16-28` 跑 `--doctor` 与 `--selftest`（来源: 文件路径）。
- 三条漏洞复现脚本为一次性 `/tmp` stdin Python，不改仓库；关键输出逐条附在 3.1–3.3（来源: 下文各条「复现」命令输出）。

---

## 1. 把这段代码的性能提升 100 倍<!-- 来源: `.agent-memory/prompts/five-questions.md:29` -->

**裁决：不采纳（本轮只审不改，实测提升 `0` 倍；`100` 倍目标与底物量纲不匹配）。** 证据：`make -C review-workflow eval` 基线 `WALL=1.62`，`100` 倍目标即约 `0.0162 s`（来源: 命令输出 `WALL=1.62` 与题面 `.agent-memory/prompts/five-questions.md:29`）；`git -C review-workflow status --porcelain` 落盘前无输出，无优化实施（来源: 命令输出）。

- 基线命令与原文：`timeout 120 nice -n 10 /usr/bin/time -f 'WALL=%e USER=%U SYS=%S MAXRSS=%MKB' make -C review-workflow eval` → `WALL=1.62 USER=2.75 SYS=0.22 MAXRSS=140148KB`，`run_review selftest: OK`，`RC=0`（来源: 命令输出）。这是项目唯一固化验收面：`review-workflow/Makefile:8` → `python3 scripts/run_review.py --selftest`（来源: 文件路径）。
- 瓶颈依据（profile，不当作加速比）：`pstats.Stats('/tmp/review_workflow_selftest.prof')` → `2306000 function calls ... in 8.416 seconds`；`scripts/stats_recompute.py:1(<module>)` 累计 `7.420 s`，`scipy/stats/__init__.py:1(<module>)` 累计 `7.000 s`（来源: 命令输出）。入口在 `review-workflow/scripts/run_review.py:103-105` 顶层 `import stats_recompute`，真正重导入是 `review-workflow/scripts/stats_recompute.py:28` 的 `from scipy.stats import chi2 as chi2_dist`（来源: 文件路径）。
- 启动成本下限：`python3 -c "pass"` → `WALL=0.02`；`python3 -c "import scipy.stats"` → `WALL=0.77`（来源: `/usr/bin/time` 命令输出）。`0.0162 s` 目标已低于本机 `scipy.stats` 导入成本（来源: 前述两个命令输出与 `WALL=1.62/100` 的算术）。
- 真实可达倍数：`0`，因为本轮未改任何源码（来源: `git -C review-workflow status --porcelain` 落盘前无输出）；若做「按需导入 R4 / 缓存 scipy 分布对象」只是常数级收益，**未测量**，不写为收益（来源: profile 输出的瓶颈位置与题面通用约束 `.agent-memory/prompts/five-questions.md:11-13`）。

## 2. 删掉一半代码，同时保留所有功能<!-- 来源: `.agent-memory/prompts/five-questions.md:33` -->

**裁决：不采纳（可证安全删除量为 `0` 行；的一半目标约 `5151.5` 行，来源: `10303 total` ÷ `2` 与命令输出）。** 证据：`wc -l` 与 `selftest` 输出见 verifier；未删任何源码（来源: `git -C review-workflow status --porcelain` 落盘前无输出）。

- 规模：`review-workflow/scripts` 与 `examples` 共 `54` 个 Python 文件、`10303 total` 行（来源: `find ... | xargs -0 wc -l | tail -1` 与 `/tmp/gsm8k_dead_scan3.py` 输出）；另有 `45 review-workflow/templates/echarts.min.js` 与 `31 review-workflow/scripts/run_s5_chain.sh`（来源: `wc -l` 命令输出）。`10303` 的一半为 `5151.5` 行（来源: `10303 total` 输出与题面目标 `.agent-memory/prompts/five-questions.md:33`）。
- 功能保全判据：`timeout 120 nice -n 10 make -C review-workflow eval` → `run_review selftest: OK`，`RC=0`（来源: 命令输出）；无测试文件（`find ...` 无输出，来源: 命令输出），故用项目自带 selftest 作为最小断言面；未删测试、未改断言（来源: `git -C review-workflow status --porcelain` 落盘前无输出）。
- 死符号扫描：`python3 /tmp/gsm8k_dead_scan3.py review-workflow scripts examples` → `FILES=54 DEFS=290 ZERO_NAME_USE=4`（来源: 命令输出）。四处为 `scripts/opencode_shim.py:123` 的 `do_POST`、`:143` 的 `do_GET`、`:153` 的 `log_message`（HTTP 框架回调，来源: `review-workflow/scripts/opencode_shim.py:122-154`）与 `scripts/run_review.py:678` 的 `count_severities`（公开辅助函数，来源: `review-workflow/scripts/run_review.py:678-692`）。零调用不等于可删；保守可证安全删除量为 `0` 行（来源: 上述四处路径与 AST 扫描输出）。
- 重复/可搬移代码：`examples` 合计 `1589` 行、`scripts` 合计 `8714` 行（来源: `find ... | xargs -0 wc -l | tail -1` 输出）。`examples/scievalsuite_v6/` 多为一次性调查脚本，`README.md:127-180` 把它们当实战证据链登记，删掉会破坏可复算性，不属「保留所有功能」的合法瘦身来源（来源: `review-workflow/README.md:127-180`）。

## 3. 找出所有潜在的边界条件和逻辑漏洞<!-- 来源: `.agent-memory/prompts/five-questions.md:37` -->

**裁决：采纳（六类已枚举，发现 `3` 条可复现真漏洞；本轮不修，列待办）。** 「所有」不可证，故按输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限逐类扫，只报可复现项与已查判据（来源: 题面 `.agent-memory/prompts/five-questions.md:37-40` 与本节 `3.1–3.3` 复现输出）。

### 3.1 磁盘 manifest 绝对路径绕过 root（输入域 / 权限）— 真漏洞<!-- 来源: `review-workflow/scripts/verify_manifest.py:86-93` -->

`review-workflow/scripts/verify_manifest.py:88` 直接 `f = root / p`，`pathlib` 在 `p` 为绝对路径时丢弃 `root`（来源: 文件路径）。
复现：`python3 - <<'PY'` 临时建 `root` 与外部 `outside.txt`，manifest 写绝对 `path` 与真实 sha256，调用 `verify_manifest.verify(None, mf, root, None)` → `ENTRY= {'path': '/data2/tmp/tmpiybznmb2/outside.txt', 'status': 'OK', ... 'ok_sha': True, 'ok_size': True}`，`SUMMARY= {'manifest_entries': 1, 'ok': 1, ..., 'verdict': 'PASS'}`（来源: 本轮 stdin Python 命令输出）。
后果：R2b 可对声明 root 之外的文件给出 `PASS`，投稿包审计的边界失效（来源: `review-workflow/scripts/verify_manifest.py:115-120` 的 verdict 逻辑与复现输出）。修法：`p` 先拒绝绝对路径与 `..`，再要求 `(root / p).resolve().is_relative_to(root.resolve())`（来源: `review-workflow/scripts/verify_manifest.py:86-93`）；验证：同一复现输入必须返回 `MISSING`/`ERROR`，合法相对路径仍 `PASS`（来源: 复现命令与 `review-workflow/scripts/verify_manifest.py:165-180` 的 selftest）。不修理由：本轮只审不改（来源: 用户指令 `m00001`）。

### 3.2 损坏的 prior gates 被静默丢弃，增量运行虚假 PASS（失败注入）— 真漏洞<!-- 来源: `review-workflow/scripts/run_review.py:1160-1183` -->

`review-workflow/scripts/run_review.py:1167-1170` 对 `gates.json` 的 `JSONDecodeError` 直接 `return results`，不告警、不降低门禁（来源: 文件路径）。
复现：`python3 - <<'PY'` 写 `out/gates.json` 为截断 JSON `{"stages":{"R2":{"gate":"FAIL","metric":"prior"}}`，调用 `_merge_prior_stages(out, {'R7': ...})` → `MERGED_STAGES= ['R7']`；随后 `stage_r7({'name':'repro',...}, out, {'R7': ...}, None)` → `OVERALL_AFTER= PASS`，`STAGES_AFTER= ['R7']`（来源: 本轮 stdin Python 命令输出）。
后果：全量跑出的 `R2=FAIL` 在 prior 文件损坏后消失，子集运行给出 `overall=PASS`（来源: 复现输出与 `review-workflow/scripts/run_review.py:1188-1197`）。修法：解析失败时写入 `R0` WARN 或改用独立 `gates.json` 原子写 + 校验和，禁止静默回退（来源: `review-workflow/scripts/run_review.py:1164-1170`）；验证：注入同样截断 JSON 必须 exit≠0 或 `overall≠PASS`，正常 merge 的 selftest 断言 `review-workflow/scripts/run_review.py:1648-1651` 仍绿（来源: 文件路径）。不修理由：本轮只审不改（来源: 用户指令 `m00001`）。

### 3.3 shim 的 per-session 模型选择被全局 MODEL 覆盖（并发 / 逻辑）— 真漏洞<!-- 来源: `review-workflow/scripts/opencode_shim.py:33,56,90-95` -->

`session.selectModel` 只写 `SESSIONS[sid]['model']`（`review-workflow/scripts/opencode_shim.py:94`），后台线程 `_run_opencode` 却用全局 `MODEL`（`review-workflow/scripts/opencode_shim.py:56`）（来源: 文件路径）。
复现：`python3 - <<'PY'` 打桩 `shutil.which`/`subprocess.run`，`sh.MODEL='global/model'`，调用 `session.create` + `session.selectModel(provider='other', model='chosen')` + `_run_opencode(sid,'hi')` → `SESSION_MODEL= other/chosen`，`ACTUAL_CMD= ['/fake/opencode', 'run', '-m', 'global/model']`（来源: 本轮 stdin Python 命令输出）。
后果：多会话各自选模型时，实际发往 CLI 的是最后一个全局值，审稿 R3/R6 LLM 裁决可能走错模型；`LOCK` 保护了 `SESSIONS` 但没有保护「选择→使用」的语义（来源: `review-workflow/scripts/opencode_shim.py:31-34,64-76,90-107` 与复现输出）。修法：`_run_opencode` 读取 `sess['model'] or MODEL`，`session.selectModel` 拒绝未知 session（来源: `review-workflow/scripts/opencode_shim.py:56,90-95`）；验证：两个 session 选不同模型时各自 cmd 的 `-m` 不同（来源: 复现脚本）。不修理由：本轮只审不改（来源: 用户指令 `m00001`）。

### 3.4 六类枚举的其余类（每类写「查了什么、结论」）<!-- 来源: `.agent-memory/prompts/five-questions.md:37-40` -->

- **输入域**：查了 `--stages` 白名单 `review-workflow/scripts/run_review.py:1811-1814`、`.json` 解析容错 `review-workflow/scripts/audit_package.py:126-142`、manifest 路径 `review-workflow/scripts/verify_manifest.py:86-93`；结论：前两者有明确拒绝或 fallback，第三方为 `3.1` 真漏洞（来源: 文件路径与复现输出）。
- **并发**：查了 shim 的 `THREADINGHTTPServer`/`LOCK`/后台线程 `review-workflow/scripts/opencode_shim.py:31-34,47-78,81-119`；结论：`SESSIONS` 读写有锁，但 `MODEL` 的语义被全局覆盖，见 `3.3`（来源: 文件路径与复现输出）。
- **失败注入**：查了 prior gates 解析 `review-workflow/scripts/run_review.py:1167-1170`、zip 条目读取 `review-workflow/scripts/audit_package.py:184-187`、manifest JSON parse `review-workflow/scripts/verify_manifest.py:95-98`；结论：前两者静默跳过，`3.2` 可复现为门禁污染，后两者属于「不可解析即不采信」的合理降级（来源: 文件路径与复现输出）。
- **资源上限**：查了证据扁平化 `obj[:200]`（`review-workflow/scripts/number_reconcile.py:64-66`）、辩论截断 `MAX_ISSUES=20`（`review-workflow/README.md:107`）、本机重活 `nice -n 10` 与 `timeout ≤120s`（来源: 文件路径与 `python3 scripts/resource-guard.py --check` 的 `RC=1` 输出）；结论：有显式上限/明示，未发现新的越界命中（来源: 上述路径）。
- **时序**：查了 R6 断点续跑 `review-workflow/scripts/run_review.py:772-799`、收敛轮数 `max(1, int(converge or 1))` `review-workflow/scripts/run_review.py:844`、`timestamp` 仅用于报告（`review-workflow/scripts/run_review.py:1200`）；结论：轮次缓存与轮数有下限保护，未发现可复现时序漏洞（来源: 上述路径与 `run_review selftest: OK` 命令输出）。
- **权限**：查了提权/破坏性命令 `grep -rn 'sudo|chmod|rm -rf' review-workflow/scripts --include='*.py'` 无命中（来源: 命令输出），以及 manifest root 边界 `review-workflow/scripts/verify_manifest.py:86-93`；结论：无新命中，`3.1` 是已知越界项（来源: 复现输出）。

## 4. 假设你有无限时间，重新审视整个技术方案<!-- 来源: `.agent-memory/prompts/five-questions.md:41` -->

**裁决：采纳「把门禁状态改为不可变运行快照」的方向，不采纳整体重写。** 最贵的一个决定是把 `gates.json` 当成可变状态，并让 `--stages` 子集运行回载它（来源: `review-workflow/scripts/run_review.py:1160-1188` 与 `review-workflow/README.md:143` 记录的增量覆盖 bug）。

- 现状代价：`run_review.py` 单文件 `1820` 行编排 `16` 个阶段（来源: `wc -l review-workflow/scripts/run_review.py` 输出与 `review-workflow/README.md:89-108`）；门禁回载依赖 `STAGE_REPORTS` 映射 + 每阶段 JSON + 合并逻辑 `review-workflow/scripts/run_review.py:170-176,1160-1183`（来源: 文件路径）。`3.2` 已证明该决定的失败面是「静默 PASS」，不是纯理论（来源: 复现输出 `OVERALL_AFTER= PASS`）。
- 如果今天重做：每次运行写不可变 `run/<id>/stage-results/<stage>.json` 与 `run.json`（含 stage id、输入 hash、gate、metric），R7 只读本次快照；跨运行比较走 `--diff`/`dashboard.py`，不靠覆盖 `gates.json`（来源: `review-workflow/scripts/run_review.py:1186-1219` 与 `review-workflow/scripts/dashboard.py:1-20`）。这是真该改，因为已经出现过增量覆盖 bug（来源: `review-workflow/README.md:143`）。
- 迁移成本与回滚点：影响面至少 `1820` 行的 `review-workflow/scripts/run_review.py`、`286` 行的 `review-workflow/scripts/dashboard.py`、`648` 行的 `review-workflow/scripts/calibrate.py`（来源: `wc -l` 命令输出）；`5` 个 CI 工作流需同步验证（来源: `find review-workflow/.github/workflows -maxdepth 1 -type f` 输出）。人力和墙钟**未测量**，不写估算数字（来源: 题面通用约束 `.agent-memory/prompts/five-questions.md:11-13`）。回滚点：基线 HEAD `1caff752ac3b486fab6b7316988d5814e818e7dc` 且落盘前工作树干净，源码回滚可用单 commit revert（来源: `git -C review-workflow rev-parse HEAD` 与 `git -C review-workflow status --porcelain` 输出）。
- 真该改 vs 更优雅：真该改 = 不可变快照 + `3.1–3.3` 的边界修复；只更优雅 = 把 `examples/scievalsuite_v6/` 的一次性调查脚本合并成统一 CLI，会破坏 `review-workflow/README.md:127-180` 的证据链，不采纳（来源: 文件路径）。
- 交叉检查：方案层只改状态模型，不改变第 `1` 条实测 `0` 倍优化的事实（来源: `git -C review-workflow status --porcelain` 落盘前无输出与 `WALL=1.62` 输出）；第 `2` 条的「删一半」仍不成立，因为 `10303` 行中可证安全删除为 `0` 行（来源: AST 扫描 `DEFS=290 ZERO_NAME_USE=4` 输出与逐项判定）。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍<!-- 来源: `.agent-memory/prompts/five-questions.md:45` -->

**裁决：采纳（只列 `3` 项有判据的差距；本轮只审不改，改动列待办）。** 每项给「现状证据 → 改法 → 验证方式」（来源: 题面 `.agent-memory/prompts/five-questions.md:45-49`）。

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| `5.1` | `make -C review-workflow eval` 输出含 `SyntaxWarning: invalid escape sequence '\c'`，定位 `review-workflow/scripts/citation_check.py:2`（来源: 命令输出与文件路径） | docstring 中 `\cite` 未转义，未来 Python 版本可能变成 SyntaxError（来源: 命令输出） | docstring 改 raw string 或写 `\\cite`（来源: `review-workflow/scripts/citation_check.py:2-8`） | `python3 -W error::SyntaxWarning -m py_compile scripts/citation_check.py` 无告警且 `make eval` 仍 `OK`（来源: `make eval` 命令输出 `run_review selftest: OK`） |
| `5.2` | `review-workflow/.github/workflows/pr-checks.yml:16` 为 `python -m compileall -q . \|\| true`，`:19` 为 `pip install -q -r requirements.txt \|\| true`（来源: 文件路径） | 语法错与依赖失败被吞，PR 门可能假绿（来源: 同上两行） | 去掉 `\|\| true`，让语法/安装失败显式 exit≠0（来源: `review-workflow/.github/workflows/pr-checks.yml:15-20`） | 注入一个语法错误文件后 CI 必红；修复后 `checks.yml:28` 的 `--selftest` 仍绿（来源: `review-workflow/.github/workflows/checks.yml:28` 与本轮 `make eval` 输出） |
| `5.3` | `find review-workflow -type f \( -name 'test_*.py' -o -name '*_test.py' -o -path '*/tests/*' \)` 无输出；`review-workflow/Makefile:8` 只有 selftest；`3.1–3.3` 已给出 `3` 条可复现输入（来源: 命令输出、文件路径与 3.1–3.3 复现输出） | 没有回归测试承载这 `3` 类失败面（来源: `find` 输出与复现输出） | 加最小 pytest 文件覆盖 `verify_manifest` 绝对路径拒绝、损坏 `gates.json` 不回退 PASS、shim session 模型生效（来源: `3.1–3.3` 的复现输入） | 修前 `pytest -q` 红、修后绿；本轮基线 `make eval` 为 `RC=0`（来源: 复现输出与 `make eval` 命令输出） |

不属于本轮的差距：`review-workflow/requirements.txt:10-13` 用 `>=` 不 pin（来源: 文件路径），本机 `WALL=0.77` 的 `scipy.stats` 导入实测来自 `python3 -c "import scipy.stats"`（来源: 命令输出）；版本治理未在本轮改（来源: 用户指令 `m00001`）。CI 远端实跑结果本轮未验证，只审了本地工作流文件（来源: `find review-workflow/.github/workflows -maxdepth 1 -type f` 输出）。

---

## 收尾裁决与待办<!-- 来源: `.agent-memory/prompts/five-questions.md:51-57` -->

### 五条裁决<!-- 来源: 题面收尾要求 `.agent-memory/prompts/five-questions.md:51-55` -->

- `Q1` 不采纳：实测提升 `0` 倍，`100` 倍目标约 `0.0162 s` 低于 `scipy.stats` 导入 `WALL=0.77`（来源: `git status` 无变更、`WALL=1.62` 与 `WALL=0.77` 命令输出）。
- `Q2` 不采纳：`10303` 行代码的一半约 `5151.5` 行，可证安全删除 `0` 行（`FILES=54 DEFS=290 ZERO_NAME_USE=4` 且四处均为框架/公开入口，来源: `wc -l` 与 AST 扫描输出）。
- `Q3` 采纳：六类枚举完成，真漏洞数 `3`，见 `3.1–3.3` 的 `path:line` 与复现输出（来源: 本节复现命令输出）。
- `Q4` 采纳方向：不可变运行快照替换可变 `gates.json`；迁移影响至少 `1820 + 286 + 648` 行，回滚点 HEAD `1caff752ac3b486fab6b7316988d5814e818e7dc`（来源: `wc -l` 与 `git rev-parse HEAD` 输出）。
- `Q5` 采纳：`3` 项有判据差距，见 `5.1–5.3`（来源: 表格各行命令输出与文件路径）。

### 未做 / 做不到清单<!-- 来源: `.agent-memory/prompts/five-questions.md:55-57` -->

- **未做（本轮只审不改）**：`3.1` manifest 绝对路径拒绝、`3.2` 损坏 prior gates 不静默回退、`3.3` shim 按 session 取模型；`5.1` docstring 转义、`5.2` CI 去 `|| true`、`5.3` 三条 pytest 回归；第 `4` 条不可变快照迁移（来源: 用户指令 `m00001` 与各条 `path:line`）。建议顺序：先补 `5.3` 回归，再修 `3.2`、`3.1`、`3.3`，最后 `5.1`、`5.2` 与快照迁移（来源: `3.1–3.3` 严重度与 `README.md:143` 的历史 bug）。
- **做不到**：`100` 倍性能目标（基线 `WALL=1.62`，目标约 `0.0162 s`，本机空解释器 `WALL=0.02`，来源: `/usr/bin/time` 命令输出）；「找出所有边界」的穷尽性证明（六类已枚举但只能给可复现项，来源: 题面 `.agent-memory/prompts/five-questions.md:37-40`）；CI 远端实跑与人力/墙钟估算（来源: 本轮仅本地命令与 `find review-workflow/.github/workflows` 输出）。
- **没做**：不改源码/数据/配置、不 commit/push（来源: `git -C review-workflow status --porcelain` 落盘前无输出与用户指令 `m00001`）。
- **一句话总结**：先补「损坏 prior gates 不回退 PASS」的回归测试并修 `3.2`，因为它能让增量审稿把证据层 FAIL 静默变成 `overall=PASS`（来源: `review-workflow/scripts/run_review.py:1167-1170` 与复现输出 `OVERALL_AFTER= PASS`）。
