<p align="center"><img src="skills/schedule-five-hour-greetings/assets/icon.svg" alt="EarlyBird" width="68"></p>

# Codex EarlyBird · 早鸟计划

自己选每天几点开工。EarlyBird 把接下来的问候排在白天，每隔五小时一次，晚上安静下来。

[English](README_EN.md) · [复制提示词](PROMPT.md) · [查看 Skill](skills/schedule-five-hour-greetings/SKILL.md) · [更新记录](CHANGELOG.md)

## 30 秒上手

在支持云端定时任务的 ChatGPT 对话里粘贴下面这段，把 09:30 换成你自己的时间。

```text
请设置一个名为「五小时开工问候」的云端定时任务。按我的本地时间，每天从 09:30 开始，每隔 5 小时一次，23:00 前结束。次日从相同时间重新开始。已有相同任务就沿用，不要重复创建。设置后告诉我每天的时刻和下次运行时间。若不支持创建任务，请说明。

每次运行时只在当地时间 06:00（含）至 23:00（不含）发送“你好，我们来工作吧”，其余静默。不调用工具，不查网页，不重试，不附链接。
```

想让它先问你几点开工？使用[交互式提示词](PROMPT.md#中文)。也可以只说“先给我看时间表，不要创建任务”。

## 选一个适合自己的起点

| 每日开始 | 当天的计划时刻 | 次数 |
| --- | --- | ---: |
| 06:00 | 06:00、11:00、16:00、21:00 | 4 |
| 08:00 | 08:00、13:00、18:00 | 3 |
| 09:30 | 09:30、14:30、19:30 | 3 |
| 10:00 | 10:00、15:00、20:00 | 3 |
| 18:00 | 18:00 | 1 |

每天从所选时间重新开始。18:00 之后的下一轮刚好是 23:00，已经进入静默期，所以当天只排一次。实际运行可能提前或延迟，临近边界的提醒可能被跳过。

## 安装 Skill

常用时可以安装 [`schedule-five-hour-greetings`](skills/schedule-five-hour-greetings)，通过对话预览、调整时间或切换固定时段。只想使用问候功能，复制上面的提示词即可。

1. 下载并检查 [Skill 文件夹](skills/schedule-five-hour-greetings)。保留 `SKILL.md`、`agents/` 和 `assets/` 的相对位置。
2. 在支持导入 Skill 的客户端按界面提示导入。使用本地 Codex 时，可将整个 `schedule-five-hour-greetings` 文件夹放到用户目录下的 `.agents/skills/` 中。
3. 在支持定时任务的环境里发送下面的指令。

```text
用 $schedule-five-hour-greetings 帮我设置开工问候，先问我几点开始。
```

若当前环境只能生成时间表，复制[提示词](PROMPT.md)到支持定时任务的 ChatGPT 对话完成设置。安装 Skill 本身不会创建任务。仓库没有后台服务，不需要你提供账号密码或 API 密钥。

## 调整或停用

- **改时间**　“把五小时开工问候改成每天早上 9 点半开始，更新原任务。”
- **先预览**　“如果从 07:45 开始，一天会提醒几次？先不要保存。”
- **停止运行**　“暂停五小时开工问候。”也可以在 ChatGPT 定时任务列表里暂停。移除 Skill 后，已创建的任务仍需单独管理。

## 它和五小时额度有什么关系？

对有五小时限制的账户，上一周期结束后，首次实际计入该额度的请求才会开启新周期。问候按钟点运行，无法确认它恰好触发了新周期，也不会增加或结转额度。静默任务也可能消耗用量。默认模式不查余额、不轮询网页。以账户的用量页面为准。

[OpenAI 用量说明](https://help.openai.com/en/articles/20001516) · [定时任务说明](https://help.openai.com/en/articles/10291617) · [Skill 规范](https://agentskills.io/specification)

独立社区项目，与 OpenAI 无隶属关系。采用 [MIT 许可证](LICENSE)。
