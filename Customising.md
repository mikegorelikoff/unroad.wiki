# Customising

## Ask in plain words

- "Teach me context engineering next."
- "Only show me foundation topics for now."
- "Let me type in labs only when I ask; otherwise coach me."
- "I already know hooks, skip that topic."

The skills turn that into settings.

## Lasting settings

Each skill reads settings from files, so you or your team can change behaviour without editing the skills:

| File | Who |
|---|---|
| `.agents/custom/<skill>.toon` in a project | the team; commit it |
| `.agents/custom/<skill>.user.toon` in a project | you; keep it out of git |

Useful settings in `ur-learn`: `coach_mode` (`coach` or `pair`), `min_reflection_chars`, `max_repairs`, `lab_root`. Every skill's `customize.toon` lists all settings with a comment explaining each.
