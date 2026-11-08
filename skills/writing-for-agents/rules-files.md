<!-- 合并自 addyosmani/agent-skills（commit 301b02b）· 原技能 context-engineering 的 Level 1「Rules Files」· MIT。原文保留，仅拆分重排。 -->
<!-- 同源的其余章节见 ../../productivity/handoff/context-engineering.md。 -->

# Rules Files

Create a rules file that persists across sessions. This is the highest-leverage context you can provide. It sits at the top of the context hierarchy: always loaded, project-wide, and paid for on every turn — so it must earn its lines.

## The project rules file

```markdown
# Project: [Name]

## Tech Stack
- React 18, TypeScript 5, Vite, Tailwind CSS 4
- Node.js 22, Express, PostgreSQL, Prisma

## Commands
- Build: `npm run build`
- Test: `npm test`
- Lint: `npm run lint -- --fix`
- Dev: `npm run dev`
- Type check: `npx tsc --noEmit`

## Code Conventions
- Functional components with hooks (no class components)
- Named exports (no default exports)
- colocate tests next to source: `Button.tsx` → `Button.test.tsx`
- Use `cn()` utility for conditional classNames
- Error boundaries at route level

## Boundaries
- Never commit .env files or secrets
- Never add dependencies without checking bundle size impact
- Ask before modifying database schema
- Always run tests before committing

## Patterns
[One short example of a well-written component in your style]
```

**Equivalent files for other tools:**
- `.cursorrules` or `.cursor/rules/*.md` (Cursor)
- `.windsurfrules` (Windsurf)
- `.github/copilot-instructions.md` (GitHub Copilot)
- `AGENTS.md` (OpenAI Codex)

## Writing the file

- Cover the four things an agent cannot discover by looking: tech stack, commands, conventions, and boundaries.
- Record the unwritten convention and the gotcha no config confesses; leave one-file, one-command lookups to the environment.
- Keep each rule in one place. A rule repeated in the rules file and in a skill is one meaning in two places, and it drifts.
- Cut anything the agent already does by default; a no-op line pays load every turn to say nothing.
- Front-load the trigger words in whatever pointer loads the file, and keep the file short enough that the pointer stays honest.
