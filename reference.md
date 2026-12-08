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
      "session": null,
      "contentHash": "sha256 of SKILL.md, omit if you cannot compute it"
    }
  ]
}
```

`category`：`skill-copy`、`skill-catalog`、`preference`、`bot`、`project-handoff`。

`obtain`：`copy`（包内有文件）、`catalog`（只有获取步骤）、`manual`（要用户指定落点或亲手处理）。

`requirements` 只描述还缺什么。不写「必须回到某路径」。从 skill 正文和 frontmatter 里已写明的命令、连接、变量名、运行环境摘取。变量只留名字。

`sensitivity`：`public`、`preference`、`redacted`。

`session` 只用于项目交接：`resumed`、`fresh`、`cold`。其他条目用 `null`。

`contentHash` 只放可复制 skill 的 `SKILL.md` 的 sha256。算不出就省略该字段，不要填假值。还原时两边都有哈希就用哈希比对；否则在两边都能读到正文时再比正文。

同名 skill 要写入同一个目录时，后一个目录名加短后缀，并在该条目的 `description` 里写明，避免互相覆盖。

`bundlePath` 对仅登记条目写成 `skills/catalog.md#条目id`。`catalog.md` 里用对应标题，方便还原时找到那一节。

项目目录名从项目称呼生成，只保留字母、数字和连字符。空了就用 `project-1` 这类序号。不要包含 `/`、`\` 或 `..`。

`source.json` 只放来源指纹，不放密钥，也不把绝对路径写成还原前提。字段：`os`、`skillsListCount`、`connectionsSeen`、`wroteSecrets`（恒为 `false`）、`skipped`。`skipped` 的每项是被跳过文件的相对路径和原因，相对路径相对于所复制的 skill，不是这台机器的绝对路径。某条 skill 点名的命令、连接和运行环境写进该条目的 `requirements`，而且只写获取步骤或 frontmatter 标明必需的那些。

## 复制时跳过

留在该 skill 目录内。这些目录不复制：`node_modules`、`.git`、`dist`、`build`、`__pycache__`、`.venv`、`venv`。这些文件不复制：`.env`、`.env.*`、`credentials.json`、`*.pem`、`id_rsa`、`*.key`。不跟随指向该目录之外的链接。单文件超过 1MB 的跳过，除非用户点名要带。跳过的写入 `source.json` 的 `skipped`，并在包内 `README.md` 列文件名和原因。一项复制失败就记入 `skipped`，继续其余条目。

## 状态

还原报告里每条用一个状态加一句原因：

| 状态 | 含义 |
| --- | --- |
| 已在且一致 | 同名，且哈希或正文一致。默认不覆盖 |
| 同名但不同 | 同名，但哈希或正文不同。问覆盖、跳过，还是并列 |
| 已在列表里 | 同名，但这边看不到正文，无法比对 |
| 可以放入 | `obtain` 为 `copy`，且已确认本 agent 的 skill 目录 |
| 只有获取步骤 | 列表里没有，包内也没有可复制正文 |
| 需要指定落点 | 偏好、人设、例行任务，或还不知道 skill 目录 |
| 看起来跑不起来 | 点名的命令、连接或运行环境在这边对不上 |
| 缺密钥 | 有变量名，值不在包里 |
| 阅读即可 | 项目交接，不是安装项 |
| 未写入 | 用户没选，或项目会话没写成 |

「看起来跑不起来」只在获取步骤或 frontmatter 写明了必需的命令、连接或运行环境，而这边没有时使用。正文里随口提到的工具不算。同名已在列表里仍可报告缺口，但不要因此把它说成不可还原。另一种操作系统上的脚本、正文写死的盘符，记入原因。换了一个目录不算不兼容。

报告先收成三组，再让用户从组里划掉单条：

- 建议写入：可以放入，以及用户还想覆盖的「同名但不同」
- 已就绪不用写：已在且一致、阅读即可
- 要你处理：只有获取步骤、需要指定落点、缺密钥、看起来跑不起来、已在列表里但无法比对

## 脱敏

不要复制 `.env`、`.env.*`、`credentials.json`、`*.pem`、令牌或 OAuth 存储。文本里的 `TOKEN`、`SECRET`、`PASSWORD`、`API_KEY` 赋值改成变量名加 `<redacted>`。拿不准的文件跳过，在 `README.md` 里记文件名和「未复制」。项目交接里出现密钥时，退回给项目会话改写，不要自己把密钥留在索引里。

## README.md 要包含的话

- 这是一份 agent kit 备份，给人和给另一个 agent。
- 交给另一个 agent 的一句：「先读本目录的 RESTORE.md。扫描你自己的 skills 列表，对照 manifest.json 做就绪报告。我选择之前不要写入。」
- 各类有什么，以及项目索引入口 `projects/INDEX.md`（若有）。
- 未复制的敏感文件名。写明把这个文件夹交给另一个 agent 即可还原，不依赖 Notion。

## RESTORE.md 要写入的步骤

把下列步骤原文写入 `RESTORE.md`，不要要求读者先去找本 skill：

1. 读 `manifest.json` 和 `README.md`。备份不在某个固定工作区里。
2. 扫描你自己的 skills 列表，按 `name` 对照。两边都能读到正文时再比对是不是同一份；有 `contentHash` 就用它。不要去某一家产品的目录里扩大搜索。
3. 确认你的 skill 目录。不知道就问用户。
4. 按包里每条的 `obtain`、`requirements` 和你列表里的有无，给出状态：已在且一致、同名但不同、已在列表里、可以放入、只有获取步骤、需要指定落点、看起来跑不起来、缺密钥、阅读即可。只有获取步骤或 frontmatter 写明了必需项而这边没有，才用「看起来跑不起来」。项目交接只阅读，不安装。
5. 把报告收成三组再给用户选：建议写入、已就绪不用写、要你处理。用户可以再从组里划掉单条。同名但内容不同时问覆盖、跳过，还是并列。已在且一致的默认不覆盖。
6. 只写入用户选中的 `copy` 文件。目录名用 frontmatter 里的 `name`。`catalog` 只展示 `obtainSteps`。偏好、人设、例行任务和项目交接只写到用户指定的位置。不要按旧路径创建项目，不要填密钥，不要擅自安装，不要运行包里的脚本。
7. 核对文件可读。skill 文件要有 `name` 和 `description`。列出已完成的，以及用户仍要亲手做的事。若选中了本 skill，最后再写入它。

## skills/catalog.md

每个仅登记条目一节：名字、说明、来源（或「来源未标明」）、获取步骤。

## 发给项目会话的请求

激活会话后，把下面这段发给它，补上项目称呼和备份目录：

```
你正在维护这个项目。请写一份交接，让另一个 agent 能接着做。
依据项目现在的文件，加上这次会话里还没落盘的决定。两边不一致时，以项目现状为准，并把未落盘的决定单独标出来。
不要写入密钥、token、密码或凭据文件内容。
只写这一份交接。不要修改项目里的其他文件，不要提交，不要部署。
用这些小节：项目是什么；现在做到哪；怎么运行和验证；约定和关键决定；正在进行的事和下一步；依赖的 skills、连接和偏好（只要名字和获取方式）；不要做什么。
请把全文写入 <备份目录>/projects/<slug>/HANDOFF.md。不能写文件就把全文回复给我。
```

## 交接正文

项目会话写 `HANDOFF.md`。备份方不要改写小节，只在文末追加一行：`session: resumed|fresh|cold` 和日期。`INDEX.md` 只做汇总，每项四行：名字、一句现状、会话种类、相对路径。现状不要包含命令或像密钥的字符串。

## 写完后核对

有一项失败就补上，或在包内 `README.md` 写明，不要宣称备份完成：

- `RESTORE.md` 写了先扫描自己的 skills 列表，并且选择之前不要写入。
- 每条 `obtain` 为 `copy` 的 `bundlePath` 都存在。
- 仅登记条目的标题能在 `skills/catalog.md` 里找到。
- 包内没有 `.env`、`credentials.json`、`*.pem`。
- `skills/copied/agent-kit-backup/SKILL.md` 存在。
- 项目交接的 `session` 和 `projects/INDEX.md` 一致。
- `source.json` 的 `wroteSecrets` 为 `false`。
