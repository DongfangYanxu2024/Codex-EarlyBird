# Codex EarlyBird · 可复制提示词

[中文](#中文) · [English](#english) · [返回首页](README.md)

## 中文

将下方两段一起粘贴到支持定时任务的对话。第一段负责设置，第二段是每天运行时的短指令。

```text
请帮我设置一个云端定时任务「五小时开工问候」。先问我每天几点开始使用，已说过就直接用。按我的本地时区，从该时刻起每隔 5 小时安排一次，到 23:00 前为止，每天重新从我选的时间开始。若起点在 23:00 至次日 06:00 的静默期内，先问我如何调整。以后我说“改成每天早上 9 点半开始”时，重算全部时段并更新原任务，不重复创建。列出每天的时间和下次运行时间，不试跑。若不支持定时任务，请直说。

每次运行时，按本地时间，仅在 06:00（含）至 23:00（不含）发一句“你好，我们来工作吧”，其余静默。每个时段最多一条。不调用工具、不查询、不重试、不附链接。
```

如果只想预览，请单独发送“按当地时间从 09:30 开始，每隔五小时一次，23:00 前结束。只列出时间，不设置任务。”

## English

Paste both paragraphs into a chat with scheduled tasks. The first configures the schedule. Only the second needs to run each time.

```text
Set up one cloud task called “EarlyBird greeting”. Ask when I want to start each day unless I already gave you a time. In my local time zone, schedule a greeting at that time and every five hours after it until just before 23:00. Restart at my chosen time each day. If my start falls in the quiet period from 23:00 to 06:00, ask how to adjust it first. Reuse a matching task. When I change the start time, recalculate the whole schedule and update the same task. List the daily times and next run without a test run. Tell me if scheduling is unavailable.

On each run, send only “Hi, let’s get to work.” if the local time is at or after 06:00 and before 23:00. Otherwise stay silent. Send at most one greeting per slot. Use no tools, lookups, retries or links.
```

For a preview only, send “Starting at 09:30 local time, list the times every five hours before 23:00. Don’t create a task.”

---

定时任务可能消耗用量，无法保证开启新的五小时周期。Scheduled tasks can use your allowance. They do not guarantee a new five-hour window.
