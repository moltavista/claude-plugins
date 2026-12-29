---
name: pause
description: Use when the user asks to pause, mute or silence fabbrica notifications in this session (/fab:pause, optionally with a duration like 30m or 1h) - quiets this session's inbox lines without a restart, until /fab:resume or the duration ends.
---

# Pause this session's fabbrica notifications

Run, in this session's shell:

```sh
fab watch pause            # until /fab:resume
fab watch pause --for 1h   # ends by itself (any Go duration: 30m, 2h, 1h30m)
```

If the user gave a duration (the command's argument, e.g. `/fab:pause 1h`), pass it as `--for`. With only `mst` installed, run `mst watch pause` instead.

Then tell the user, in one line, what the command printed.

- **What goes quiet:** this session's inbox lines: assignments, mentions, comments, status changes, PR and CI news. Other Claude Code and Codex sessions keep theirs.
- **What still comes through:** STOP requests and decision answers on the issue this session works on. Ignoring a STOP would be unsafe.
- **Where it goes meanwhile:** this session steps back from the inbox, so another running session of the same fabbrica identity takes it over. With none, it isn't shown here during the pause. Either way it stays in the user's fabbrica inbox (`list_notifications`).
- **No session found:** if the command says it isn't run from a Claude Code or Codex session, tell the user; don't guess a session id.

To end the pause, use the resume skill (`fab watch resume`).
