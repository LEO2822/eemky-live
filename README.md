# eemky-live

Public data for [eemky.xyz](https://eemky.xyz), read by the site in the browser. JSON files only; nothing here runs.

| File | What it holds | Written by |
| --- | --- | --- |
| `activity/github.json` | public GitHub contributions per day (counts only, from the public contribution calendar) | the site's scheduled GitHub Action, with its own deploy key |
| `activity/claude-code.json` | Claude Code tokens per day, split into input, cached and output, with public model ids | a scheduled job on Mangesh's Mac, with its own deploy key |
| `activity/codex.json` | Codex tokens per day, the same shape | the same Mac job |
| `listening.json` | recent songs, top artists and top songs with public YouTube Music or Last.fm links | the site's scheduled GitHub Action |

Days are calendar days in Asia/Calcutta. There are no prompts, file paths, project or repository names, session ids or costs in any file: every file passes a strict schema and a leak check before it is pushed, and the site validates each file again before showing it. Each writer only fast-forwards and only touches its own files.
