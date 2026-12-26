---
name: resume
description: Use when the user asks to resume, unmute or turn fabbrica notifications back on in this session (/fab:resume) after a pause - ends this session's fab watch pause.
---

# Resume this session's fabbrica notifications

Run, in this session's shell:

```sh
fab watch resume
```

With only `mst` installed, run `mst watch resume` instead.

Then tell the user, in one line, what the command printed. Inbox lines come through here again. What arrived during the pause is in the user's fabbrica inbox (`list_notifications`), so offer to read it if the user wants to catch up.
