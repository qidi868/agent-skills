# Agent Skills

本仓库是 **YtgAi 项目的 Agent Skills 集合**，供 AI Agent 在对话中自动识别并调用。

每个 skill 是一个独立目录，内含 `SKILL.md`（工作流与输出规范）及配套参考文档。Agent 根据用户意图匹配对应 skill，按既定流程完成任务。

## Skills

| Skill | 用途 |
|---|---|
| [dav-opinion](./dav-opinion/) | **财经大V直播日报** — 基于项目内已整理的高门槛财经大V直播数据源，生成昨日（T-1）直播观点日报、摘要与盘后速递（含市场态度速览、按大V分组的重点观点、共识与分歧等）。仅支持昨日内容，不支持今日实时；默认在对话中返回 Markdown，可按需保存为 `.md` 或 `.html` 文件。 |
