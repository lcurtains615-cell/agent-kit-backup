# 备份包参考

备份时把下面的文字写进包里。还原时以包内 `RESTORE.md` 为准，不要求目标 agent 先装本 skill。

## 包结构

```
agent-kit-YYYYMMDD-HHMM/
  README.md
  RESTORE.md
  manifest.json
  source.json
  skills/copied/<skill-name>/
  skills/catalog.md
  preferences/
  bot/
  projects/INDEX.md
  projects/<slug>/HANDOFF.md
```

没有内容的目录不要建。`skills/copied/agent-kit-backup/` 始终写入。

## manifest.json

```json
{
  "version": 1,
  "createdAt": "ISO-8601",
  "items": [
    {
      "id": "skill:example",
      "category": "skill-copy",
      "name": "example",
      "description": "",
      "obtain": "copy",
      "obtainSteps": "",
      "requirements": {
        "commands": [],
        "connections": [],
        "envVarNames": [],
        "environments": []
      },
      "bundlePath": "skills/copied/example/",
      "sensitivity": "public",
      "session": null
    }
  ]
}
```

`category`：`skill-copy`、`skill-catalog`、`preference`、`bot`、`project-handoff`。

`obtain`：`copy`（包内有文件）、`catalog`（只有获取步骤）、`manual`（要用户指定落点或亲手处理）。

`requirements` 只描述还缺什么。不写「必须回到某路径」。从 skill 正文和 frontmatter 里已写明的命令、连接、变量名、运行环境摘取。变量只留名字。

`sensitivity`：`public`、`preference`、`redacted`。

`session` 只用于项目交接：`resumed`、`fresh`、`cold`。其他条目用 `null`。

`source.json` 只放来源指纹，不放密钥，也不把绝对路径写成还原前提。字段用 agent 看得到的事实：`os`、`skillsListCount`、`connectionsSeen`、`wroteSecrets`（恒为 `false`）。某条 skill 点名的命令、连接和运行环境写进该条目的 `requirements`，不要另起一套必须回到原机器的条件。

## 状态

还原报告里每条用一个状态加一句原因：

| 状态 | 含义 |
| --- | --- |
| 已在列表里 | 本 agent 的 skills 列表已有同名条目 |
| 可以放入 | `obtain` 为 `copy`，且已确认本 agent 的 skill 目录 |
| 只有获取步骤 | 列表里没有，包内也没有可复制正文 |
| 需要指定落点 | 偏好、人设、例行任务，或还不知道 skill 目录 |
| 看起来跑不起来 | 点名的命令、连接或运行环境在这边对不上 |
| 缺密钥 | 有变量名，值不在包里 |
| 阅读即可 | 项目交接，不是安装项 |
| 未写入 | 用户没选，或项目会话没写成 |

「看起来跑不起来」是启发式：同名已在列表里仍可报告缺口，但不要因此把它说成不可还原。另一种操作系统上的脚本、正文写死的盘符，记入原因。换了一个目录不算不兼容。

## 脱敏

不要复制 `.env`、`.env.*`、`credentials.json`、`*.pem`、令牌或 OAuth 存储。文本里的 `TOKEN`、`SECRET`、`PASSWORD`、`API_KEY` 赋值改成变量名加 `<redacted>`。拿不准的文件跳过，在 `README.md` 里记文件名和「未复制」。项目交接里出现密钥时，退回给项目会话改写，不要自己把密钥留在索引里。

## README.md 要包含的话

- 这是一份 agent kit 备份，给人和给另一个 agent。
- 交给另一个 agent 的一句：「先读本目录的 RESTORE.md。扫描你自己的 skills 列表，对照 manifest.json 做就绪报告。我选择之前不要写入。」
- 各类有什么，以及项目索引入口 `projects/INDEX.md`（若有）。
- Notion 链接（若有）。写明 Markdown 才是还原底稿。
- 未复制的敏感文件名。

## RESTORE.md 要写入的步骤

把下列步骤原文写入 `RESTORE.md`，不要要求读者先去找本 skill：

1. 读 `manifest.json` 和 `README.md`。备份不在某个固定工作区里。
2. 扫描你自己的 skills 列表，按 `name` 对照。不要去某一家产品的目录里扩大搜索。
3. 确认你的 skill 目录。不知道就问用户。
4. 按包里每条的 `obtain`、`requirements` 和你列表里的有无，给出状态：已在列表里、可以放入、只有获取步骤、需要指定落点、看起来跑不起来、缺密钥、阅读即可。项目交接只阅读，不安装。
5. 把报告给用户，等用户选择。同名文件先问覆盖、跳过，还是并列。
6. 只写入用户选中的 `copy` 文件。`catalog` 只展示 `obtainSteps`。偏好、人设、例行任务和项目交接只写到用户指定的位置。不要按旧路径创建项目，不要填密钥，不要擅自安装。
7. 核对文件可读。skill 文件要有 `name` 和 `description`。列出已完成的，以及用户仍要亲手做的事。

## skills/catalog.md

每个仅登记条目一节：名字、说明、来源（或「来源未标明」）、获取步骤。

## 发给项目会话的请求

激活会话后，把下面这段发给它，补上项目称呼和备份目录：

```
你正在维护这个项目。请写一份交接，让另一个 agent 能接着做。
依据项目现在的文件，加上这次会话里还没落盘的决定。两边不一致时，以项目现状为准，并把未落盘的决定单独标出来。
不要写入密钥、token、密码或凭据文件内容。
用这些小节：项目是什么；现在做到哪；怎么运行和验证；约定和关键决定；正在进行的事和下一步；依赖的 skills、连接和偏好（只要名字和获取方式）；不要做什么。
请把全文写入 <备份目录>/projects/<slug>/HANDOFF.md。不能写文件就把全文回复给我。
```

## 交接正文

项目会话写 `HANDOFF.md`。备份方不要改写小节，只在文末追加一行：`session: resumed|fresh|cold` 和日期。`INDEX.md` 只做汇总，每项四行：名字、一句现状、会话种类、相对路径。
