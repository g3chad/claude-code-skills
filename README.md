# Claude Code skills

Global skills for Claude Code, symlinked from `~/.claude/skills/`.

## Layout

Each top-level directory is one skill, with a `SKILL.md` (required) and any supporting files.

## Provenance

Initial 13 skills were copied from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT-licensed, see `LICENSE.mattpocock`). A few have local tweaks documented in `TWEAKS.md`. New skills authored locally will be marked as such.

## Skills

### Planning & design
- **grill-me** — relentless interview to resolve every branch of a plan
- **to-prd** — synthesize current conversation into a PRD (in-repo doc and/or GH issue)
- **to-issues** — break a plan/PRD into vertical-slice GH issues
- **request-refactor-plan** — interview-driven refactor plan with tiny commits
- **design-an-interface** — generate multiple interface designs via parallel sub-agents
- **domain-model** — grilling that updates `CONTEXT.md` + ADRs inline
- **ubiquitous-language** — extract DDD glossary into `UBIQUITOUS_LANGUAGE.md`

### Development
- **tdd** — red-green-refactor with vertical slices
- **improve-codebase-architecture** — find shallow-module deepening opportunities
- **triage-issue** — investigate a bug, file an issue with TDD fix plan
- **qa** — conversational bug intake → GH issues

### Meta
- **write-a-skill** — author new skills with proper structure
- **zoom-out** — get a higher-level map when unfamiliar with code

## Updating

To pull updates from mattpocock's upstream, see `TWEAKS.md` for which files have local changes that need to be preserved on merge.
