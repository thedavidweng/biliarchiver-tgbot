# biliarchiver-tgbot

Telegram Serverless front end for a BiliArchiver API. Deployed runtime files live in `schema.js`, `handlers/`, and `lib/` using bare Telegram Serverless imports (`sdk/*`, `schema`, `lib/*`).

- Run `mise run gate` before every push (`hk.pkl` enforces this on `pre-push`).
- Keep this single root `AGENTS.md`; never add `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.windsurfrules`, or `.clinerules`.
- Standards baseline: `thedavidweng/home` (`docs/standards.md`).
- Verification: `npm run check` (`node scripts/validate-project.mjs`) and `npm test` (`node --test`).
- Skills (reference only; install project-level via `npx skills add <pkg> -a codex`): `mattpocock/skills` (engineering/review), `emilkowalski/skills` (design/UI/motion), `thedavidweng/skills` (maintenance).
