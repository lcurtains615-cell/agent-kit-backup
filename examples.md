# 例子

## 交给另一个 agent

用户可以原样转发：

```
这是一份 agent kit 备份。请先读 RESTORE.md。
扫描你自己的 skills 列表，对照 manifest.json 告诉我每一项能不能在你这边用。
我选择之前不要写入。项目交接只阅读，不要按里面的旧路径去打开或创建项目。
```

## 列表里没有文件路径

某条 skill 只有名字和说明，没有目录。`obtain` 用 `catalog`，`bundlePath` 指向 `skills/catalog.md` 里的那一节。获取步骤照抄列表；列表没写就用「目标 agent 需确认本环境是否已自带」。不要因为路径看起来像插件或内置就分成两类。

```json
{
  "id": "skill:review",
  "category": "skill-catalog",
  "name": "review",
  "description": "列表里只有说明，没有可复制目录。",
  "obtain": "catalog",
  "obtainSteps": "目标 agent 需确认本环境是否已自带。",
  "requirements": { "commands": [], "connections": [], "envVarNames": [], "environments": [] },
  "bundlePath": "skills/catalog.md",
  "sensitivity": "public",
  "session": null
}
```

## 没有工作区

备份时没有打开任何项目。仍然扫描 skills 列表，仍然写到用户主目录下的备份文件夹。不要因为没有工作区就停，也不要编一个项目路径。已复制的 skill 在还原时可以落到目标 agent 的个人 skill 区。

## 同名但不是同一份

目标 agent 的列表里已有 `review`。两边的 `contentHash` 不同，或没有哈希但正文不同。状态用「同名但不同」，放进「建议写入」之前先问覆盖、跳过，还是并列。哈希和正文都对得上时用「已在且一致」，放进「已就绪不用写」，不要覆盖。

## 复制时跳过依赖目录

某个可复制 skill 的目录里有 `node_modules` 和一个 `.env`。复制其余文件，把这两项写入 `source.json` 的 `skipped`，原因分别是依赖目录和密钥文件。不要跟随指向该目录之外的链接。这一项失败时继续备份其他 skill。

## 还原时不知道 skill 放哪

报告里这些条目标成「需要指定落点」，原因写「尚未确认本 agent 的 skill 目录」。问用户目录后再改成「可以放入」。不要默认写到某家产品的个人目录。

## 不是 bot

这个 agent 没有表明自己是 bot，用户也没有指出人设或例行任务文件。类别里不要出现「Bot 人设与例行任务」，不要编一份人设，也不要假设某种 bot 工程布局。用户后来指出文件时，再单独问要不要把那些文件加进备份。

## 项目会话激活不了

用户选了两个正在维护的项目。第一个能恢复原会话：`session` 为 `resumed`，`HANDOFF.md` 用该会话的原文。第二个没有可恢复的会话。先问用户。用户同意新开一个只看项目文件的 agent 时标 `fresh`；同意由备份方冷写时标 `cold`；都不同意就在 `projects/INDEX.md` 写「未写成：没有可激活的会话」，不要补一篇看起来像原会话写的摘要。

## manifest 片段

```json
{
  "id": "project:atlas",
  "category": "project-handoff",
  "name": "atlas",
  "description": "正在维护的服务。交接由该项目会话写成。",
  "obtain": "manual",
  "obtainSteps": "阅读 projects/atlas/HANDOFF.md。这不是安装项。",
  "requirements": { "commands": [], "connections": [], "envVarNames": [], "environments": [] },
  "bundlePath": "projects/atlas/HANDOFF.md",
  "sensitivity": "public",
  "session": "resumed"
}
```

索引对应一行现状即可，例如：「鉴权改完了，下一步是补支付回调。」细节留在 `HANDOFF.md`。
