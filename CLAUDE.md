# CLAUDE.md

Working rules for AI agents editing this repository.

## This repository is public

- Never add private project material, company material, personal data (finance, tax, health, addresses, accounts), secrets, keys, tokens, local machine paths, user names or email addresses.
- Internal project names stay out. Describe them generically ("a game engine project", "another project").
- Numbers come from our own measurements. Keep the date and conditions next to each number. Mark unverified claims.

## No AI attribution

- No `Co-Authored-By` line for an AI, no session trailer, no session or project links, no "generated with" footer in commits, PR titles or bodies, release notes, docs or assets.
- Before pushing: `git log origin/HEAD..HEAD --format=%B | grep -niE 'co-authored-by|session|generated with'` must print nothing.
- `.claude/settings.json` turns off Claude Code's default attribution.

## Writing

- Docs are in Korean. Code, file names, commits and identifiers are in English.
- Technical content is concrete: real tool names, file formats, commands, measured numbers. The bigband metaphor is used only for the role-name table in `README.md`.
- No middle dots, em dashes, bold emphasis in body text, or emoji headings.

## Git

- Branch: `<type>/<issue#>-<desc>`. Conventional commits. Squash merge.
- Stage files by path. Never commit screenshots, captures or temp files.
- Update `ARCHITECTURE.md`, `ROADMAP.md` and `IMPLEMENTATION_AUDIT.md` in the same PR when structure, plans or audit results change.
