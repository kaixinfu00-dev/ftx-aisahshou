# FTX Aisahshou

给外贸中文口播做轻编辑。先找哪里念起来不顺，再确定哪些地方能改，最后把话顺一遍。保留已经定下的开头、观点、段落顺序和原稿数据。

整个技能只有一个 [SKILL.md](skills/ftx-aisahshou/SKILL.md)，在支持本地 Agent Skills 的客户端里调用即可。

## 安装

1. 在本仓库的 **Releases** 下载最新版 `ftx-aisahshou-install.zip`，解压得到 `ftx-aisahshou` 文件夹。也可以直接取仓库里 `skills/ftx-aisahshou` 这个文件夹。
2. 把整个 `ftx-aisahshou` 文件夹复制到客户端的技能目录。装好后应当是「技能目录 → ftx-aisahshou → SKILL.md」。

| 客户端 | 本机技能目录 |
| --- | --- |
| Codex | `~/.agents/skills/` |
| Antigravity（反重力） | `~/.gemini/config/skills/` |
| Claude Code | `~/.claude/skills/` |

其他客户端请使用它指定的本地技能目录。项目里也装过同名技能时，到当前项目的技能列表里确认实际加载的是哪一份。

[OpenAI 技能说明](https://learn.chatgpt.com/docs/build-skills) · [Antigravity 技能说明](https://antigravity.google/docs/skills) · [Claude Code 技能说明](https://code.claude.com/docs/en/skills)

## 使用

在客户端的技能列表里选 `ftx-aisahshou`，贴上要改的稿子。也可以直接说「用 ftx-aisahshou 把下面这条外贸口播顺一下，保留我定好的开头」。

如果只想听意见，说「只找具体问题，先别改」。

## 更新和通知

- **更新已安装的技能**　从 **Releases** 下载新版，用其中的 `SKILL.md` 替换本机同名文件。打开一个新对话，从技能列表重新选它。
- **订阅新版通知**　在仓库右上角点 **Watch → Custom → Releases**，再保存。仓库发布新版时，GitHub 会按你的通知设置提醒。
- **参与改进**　可以开 Issue 说明哪段稿子改得不合适，也可以给 `skills/ftx-aisahshou/SKILL.md` 提交 Pull Request。举例时请先去掉客户和订单信息。

[GitHub 的仓库通知说明](https://docs.github.com/en/account-and-profile/managing-subscriptions-and-notifications-on-github/setting-up-notifications/configuring-notifications)
