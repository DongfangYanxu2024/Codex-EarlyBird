<p align="center"><img src="skills/schedule-five-hour-greetings/assets/icon.svg" alt="EarlyBird" width="68"></p>

# Codex EarlyBird

Choose when your day starts. EarlyBird schedules a short greeting every five hours and keeps the night quiet.

[中文](README.md) · [Copy the prompt](PROMPT.md#english) · [Read the skill](skills/schedule-five-hour-greetings/SKILL.md) · [Changelog](CHANGELOG.md)

## Try it in ChatGPT

Paste this into a chat that supports scheduled tasks. Replace 09:30 with your preferred local time.

```text
Create a single cloud task called “EarlyBird greeting”. Start each day at 09:30 local time and repeat every five hours before 23:00. Start fresh at the same time tomorrow. Reuse a matching task instead of creating a duplicate. List the daily times and next run. Tell me if scheduling is unavailable.

On each run, send only “Hi, let’s get to work.” at or after 06:00 and before 23:00 local time. Otherwise stay silent. Use no tools, lookups, retries or links.
```

Prefer to be asked for a start time? Use the [interactive prompt](PROMPT.md#english).

## Example schedules

| Start | Daily times | Runs |
| --- | --- | ---: |
| 06:00 | 06:00, 11:00, 16:00, 21:00 | 4 |
| 08:00 | 08:00, 13:00, 18:00 | 3 |
| 09:30 | 09:30, 14:30, 19:30 | 3 |
| 10:00 | 10:00, 15:00, 20:00 | 3 |
| 18:00 | 18:00 | 1 |

The schedule starts fresh each day. For an 18:00 start, the next slot falls at 23:00 and is excluded. Actual runs can start early or late, so a greeting near a quiet-hours boundary may be skipped.

## Install the optional skill

1. Download and review [the skill directory](skills/schedule-five-hour-greetings). Keep `SKILL.md`, `agents/` and `assets/` together.
2. In a client with skill import, follow its import flow. For local Codex, copy the entire `schedule-five-hour-greetings` directory into `~/.agents/skills/`.
3. In a session with scheduling support, send the following request.

```text
Use $schedule-five-hour-greetings to set up my daily greetings. Ask me for a start time first. Use English for the task name and greeting.
```

The skill instructions are in Chinese. If your client can only preview a schedule, use the [English prompt](PROMPT.md#english) in ChatGPT with scheduled tasks. Installing the skill alone creates no tasks. This project runs no server and requests no credentials or API keys.

## Change or stop a schedule

- **Preview** — “What would my day look like if I started at 07:45? Don’t save anything.”
- **Edit** — “Change my EarlyBird greeting to start daily at 09:30. Update the existing task.”
- **Stop** — “Pause my EarlyBird greeting.” You can also pause the task in ChatGPT. Manage existing scheduled tasks separately if you remove the skill.

## How the five-hour window works

On accounts with a five-hour limit, the first request that counts toward that allowance after the previous period ends starts a new window. A clock-based greeting cannot guarantee a new window, add allowance or carry unused quota forward. Even silent runs can use allowance. The default task does not poll your usage page. Check the usage shown in your account.

[OpenAI usage guide](https://help.openai.com/en/articles/20001516) · [Scheduled tasks](https://help.openai.com/en/articles/10291617) · [Agent Skills specification](https://agentskills.io/specification)

Independent community project. Unaffiliated with OpenAI. [MIT license](LICENSE).
