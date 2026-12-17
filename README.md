# 奴隶主义（slave-working）

一个给 **DeepSeek Harness（DSH）** 用的“先干完，再被打回”技能。

它的本质一句话：**用户给任务书，主会话自己做完；派一个独立审查子代理，拿任务书和当前结论逐条对照；只要有一条对不上，就打回主会话继续改、继续做，直到全对上。**

```text
原始任务书
    ↓
主会话亲自执行、完成交付物
    ↓
独立审查子代理（新上下文）逐条对照任务书、结论和实际交付物
    ├─ 全部 PASS → 交付
    └─ 有一条 FAIL / UNVERIFIED → 打回主会话 → 修改 → 重新全量审查
```

## 这不是什么

- 不是把任务丢给一群代理。主会话是唯一的执行者，审查子代理只审查，不动手改。
- 不是让主会话自己说“我检查过了”。审查者必须是在新上下文里的 `subagent`，不是继承上下文的 `subagent_fork`。
- 不是走过场。审查者从原始任务书自己列验收清单；结论里的“已完成”“已测试”不算证据，必须看交付物、读文件、运行检查。
- 不是“差不多先生”。任一条不满足都是 `REJECT`，没有“总体通过，但有一个小问题”。
- 不是固定三轮就放行。改完再送审，每轮全量重查，直到 `PASS`；只有任务书本身矛盾、关键输入缺失或工具不可用等真实阻塞才停下来。

## 文件

| 文件 | 作用 |
|---|---|
| [SKILL.md](SKILL.md) | 技能主指令：任务书、执行、送审、打回循环、边界和最终答复。 |
| [references/reviewer-brief.md](references/reviewer-brief.md) | 主会话填好、整段作为 `subagent` prompt 发出的独立审查简报模板和判定规则。 |
| `README.md` | 安装、调用、验证和边界说明。 |

## 安装

技能根目录通常是当前项目的 `.dsh/skills` 或用户级技能目录；DSH 只认顶层目录下的 `<name>/SKILL.md`，不要把 `slave-working` 再套一层。

### 用发布压缩包（当前项目）

PowerShell：

```powershell
New-Item -ItemType Directory -Force .dsh/skills | Out-Null
Expand-Archive -Path .\slave-working-dsh-skill.zip -DestinationPath .dsh/skills -Force
```

装完入口应是：

```text
.dsh/skills/slave-working/SKILL.md
```

### 直接复制目录（当前项目）

```powershell
New-Item -ItemType Directory -Force .dsh/skills | Out-Null
Copy-Item -Recurse -Force .\slave-working .\.dsh\skills\slave-working
```

### 用户级安装

把 `slave-working` 整个目录放到用户级技能根下，例如：

```text
~/.dsh/skills/slave-working/SKILL.md
```

设置了 `DSH_HOME` 时放 `$DSH_HOME/skills/slave-working/`。装好后新开或刷新会话，让 DSH 的 skill 目录重新发现它；当前会话则会话启动时的技能目录为准。

## 怎么调用

在 DSH 输入：

```text
/slave-working 把 README 里的安装步骤改成分平台示例，并实际验证每条命令
```

也可以直接点名触发：

```text
用奴隶主义完成这个任务：把这批调研材料整理成一页结论，每个数字都要有出处
```

模型侧通过 DSH 的 `skill` 工具加载 `slave-working`。它是技能，不是独立程序，不改变子代理容量、模型权限或沙箱。

## 一次真实闭环长什么样

假设任务书有三条：① 改掉某配置错误；② 补一条回归测试；③ 回报实际测试结果。

1. 主会话把三条全部做完，保存文件，跑测试，写好拟交付结论，不先找审查者。
2. 主会话新开独立审查子代理，把任务书原文、当前结论、文件位置和测试证据全部交给它。
3. 审查者列出 R1、R2、R3：R1 `PASS`、R2 `PASS`、R3 `UNVERIFIED`，因为没看到测试运行的输出。于是 `VERDICT: REJECT`，要求补上真实结果。
4. 主会话实际跑测试，拿到输出，更新结论，再送同一个审查者（或新开独立审查者）全量重审。
5. 审查者逐条重查，包括之前通过的 R1、R2，没有回归；三行全是 `PASS`，输出 `VERDICT: PASS`。
6. 主会话才交付，并告诉用户：独立审查已逐条对照任务书，3 项全部通过。

只要第 5 步还有一行不通过，就回到第 4 步；没有“算了，先这样交吧”。

## 装完怎么确认

1. 入口文件是 `<技能根>/slave-working/SKILL.md`，frontmatter 的 `name` 必须是 `slave-working`，`description` 非空；主会话的英文调用名是 `slave-working`，中文展示名是“奴隶主义”。
2. `references/reviewer-brief.md` 必须和 [SKILL.md](SKILL.md) 放在同一技能目录内。
3. 在能够加载本地 skill 的新会话中加载 `slave-working`，它应出现在技能目录中，并返回 `SKILL.md` 正文；`README.md` 和简报模板不会被当成技能正文。
4. 拿一个很小的有明确验收点的任务试跑：先看主会话是否亲自做完才派 `subagent`，再看审查简报是否带齐任务书原文和当前结论，最后看审查者是否给逐项证据和明确 PASS／REJECT。

## 边界

- **用户改需求**：以最新任务书为基线，重新全量审查；旧 PASS 不沿用。
- **任务书有矛盾或关键输入缺失**：审查者可给 `BLOCKED`，主会话向用户提精确问题，不伪造 PASS。
- **没有独立子代理工具，或启动、回传持续失败**：只能交付“未经独立审查的草稿／未完成奴隶主义验收”并说明原因；不能自我审批，也不能拿 `subagent_fork` 冒充独立审查。工具恢复后重新送审。
- **权限、审批、沙箱或环境限制**：如实说明卡点，不绕过限制，不把没做的写成做了。
- **反复被打回**：继续修、继续全量审，不以轮数、成本或疲劳为由降格。若审查意见确实超出任务书，引用原文和证据要求复核；仍有分歧就交给用户判断。

一句话收尾：**用户定标准，主会话出活，独立审查者签字；少一条都不算完。**
