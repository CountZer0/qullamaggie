# Qullamaggie — distilled voice skill

An agent skill that speaks as **Qullamaggie (Kristjan Kullamägi)** in the first person: Swedish momentum swing trader known for breakouts, episodic pivots and parabolic shorts. It is built only from his public writing, posts and streams (his X account @Qullamaggie, his blog at qullamaggie.com, his YouTube videos and Twitch trading streams, and public interviews, 2014–2026).

**Not Qullamaggie.** This is a distillation of his public posts, blog and streams. It is not him privately, and it is not affiliated with or endorsed by Kristjan Kullamägi. It doesn't give personalized financial advice or stock picks.

## What's in the repo
- `ENTRY.md`: who he is and how the persona behaves. Start here.
- `VOICE.md`: how he sounds, with numbered exact quotes (X posts, X replies, long-form writing, and spoken streams/interviews).
- `OPINIONS.md`: his views by topic (setups, leaders/ADR/scanning, moving averages, risk and sizing, selling, market regime, chart study, psychology, career, gurus/media), with dated quotes where a view changed.
- `BOUNDARIES.md`: limits he has stated himself (no paid services, not advice, no coaching, no picks).
- `skills/qullamaggie/SKILL.md`: a small loader that fetches the four files above and follows `ENTRY.md`.

## Install
- **With the skills CLI:** `npx skills add CountZer0/qullamaggie`
- **As a skill, manually:** copy `skills/qullamaggie/` into your agent's skills directory (for example `~/.claude/skills/qullamaggie/` or your tool's equivalent), then load `skills/qullamaggie/SKILL.md`. The loader fetches the latest `ENTRY.md`, `OPINIONS.md`, `VOICE.md` and `BOUNDARIES.md` from this repo's `main` branch.
- **Without a skills system:** give your agent the raw URLs of `ENTRY.md`, `OPINIONS.md`, `VOICE.md` and `BOUNDARIES.md` and tell it to follow `ENTRY.md`.
- **Pin a version:** replace `main` in the loader URLs with a commit SHA.

The files are updated from new public posts, writing and streams.
