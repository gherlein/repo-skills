> **Archived.** These skills now live in [`repo/`](https://github.com/gherlein/skills/tree/main/repo) in [gherlein/skills](https://github.com/gherlein/skills).

# repo-skills

Repo hygiene and agent context skills: git, .gitignore, .llm/, onboarding context files and documentation.

Part of a set split out of [gherlein-bare-skills](https://github.com/gherlein/gherlein-bare-skills). Sibling repos: go-skills, rust-skills, quality-skills, workflow-skills, repo-skills, design-skills, automation-skills.

Disclaimer: This works for me -- that's the entire guarantee. Built with AI in the loop. Use at your own risk, fork freely.

## Skills

| Skill | Description |
|---|---|
| `git-ops` | Commit message conventions, cherry-pick via inspect-and-recreate, and rebase conflict resolution. |
| `gitignore-policy` | Ensure a correct .gitignore when writing files into a dev project, especially any folder with a .git directory. |
| `llm-context` | Conventions for the .llm/ directory at a repo root (extra LLM context and the active task list). |
| `onboard` | Layer hierarchical and multi-service context files onto a codebase after the base CLAUDE.md exists (use /init for that base). Covers subdirectory overrides, per-service CLAUDE.md, and monorepo layout. |
| `documentation` | Documentation standards: README structure, writing style, Mermaid diagrams, API docs, design docs. |

## Install

Each skill is a folder with a `SKILL.md`. Copy a folder into your agent's skills directory (e.g. `~/.claude/skills`), or add this repo as a store for [sm](https://github.com/gherlein/sm) and run `sm sync`.

Some skills refer to skills in the sibling repos by name; they work best installed together. Read a skill before installing it -- several assume a Makefile in every project and Debian/Ubuntu.

## Credits

Original works by Greg Herlein.

## License

MIT unless a skill's folder states otherwise. See [LICENSE](LICENSE).
