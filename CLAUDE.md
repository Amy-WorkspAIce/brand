# Notes for AI coding assistants

This is the **brand** of Amy-WorkspAIce: tokens, fonts, logos and reference pages that the apps
copy into `frontend/src/brand/`.

- **No comments in code** (ADR-0018): no `/* */` in CSS and no `<!-- -->` in HTML. Explain in
  the README; a workaround or to-do goes on a card in the AMY backlog.
- Scripts print UTF-8 (AMY-186): every Python script's entry point calls `utf8_output()` first, which reconfigures stdout and stderr to UTF-8 with `errors="replace"` (copy it from `scripts/build_css.py`), so non-ASCII text can't crash on a Windows console or a pipe. Node scripts already write UTF-8.
