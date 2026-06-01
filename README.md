# Codex Chinese Technical Writing Skill

A Codex skill for producing concrete, paste-ready Chinese academic, technical, and course-writing prose.

## Included Skill

- `chinese-citation-ready-writing`

## Why This Exists

Chinese thesis and lab-writing tasks often fail when the answer stays generic. This skill steers Codex toward finished Chinese prose with topic-specific details, measurable indicators, citation-friendly phrasing, and a style that can be submitted or revised directly.

## Install

Copy the skill folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\skills\chinese-citation-ready-writing "$env:CODEX_HOME\skills\"
```

If `CODEX_HOME` is not set, copy it into your user `.codex\skills` directory.
