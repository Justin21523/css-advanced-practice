# Repository Guidelines

## Project Structure & Modules
- Primary dirs: `exercises/<unit>/` with `index.html`, `style.css`, `tasks.md`; `projects/<name>/` for capstone builds; `notes/<topic>.md` for study notes; `assets/images|fonts` for shared media; `roadmap.md` for milestones; `README.md` for the public index; keep agent prompts in `first_prompt.md` and this file.
- Keep new assets referenced with relative paths and grouped by topic; avoid duplicating shared images across exercises.

## Build, Test, and Development Commands
- Static HTML/CSS; no build step required.
- Preview any exercise: `cd exercises/<unit> && python -m http.server 8000` then open `http://localhost:8000`.
- If you add tooling, place scripts in `package.json` (e.g., `npm run format` using Prettier) and document new commands in `README.md`.

## Coding Style & Naming Conventions
- Indent HTML/CSS with 2 spaces; prefer LF line endings.
- Use kebab-case for files and folders; reserve PascalCase for JS constructors if added later.
- Class naming: BEM-style `block__element--modifier` for reusable pieces; utility classes prefixed with `u-`; avoid over-nesting selectors.
- Favor CSS custom properties for repeated values; avoid inline styles except for quick demos.
- Keep examples minimal; add short comments only when behavior is non-obvious.

## Testing Guidelines
- Visual/manual by default: follow `tasks.md` acceptance notes in each unit and confirm expected layout/interaction.
- Capture before/after screenshots or short recordings for layout or animation changes.
- If automated tests are introduced, place them under `tests/` mirroring exercise paths; document commands (e.g., Playwright/Cypress) in `README.md` and ensure they run headless in CI.

## Commit & Pull Request Guidelines
- Conventional commits: `feat:` (new exercise/project), `fix:` (bug), `docs:` (notes/readme), `chore:` (structure/tools), `style:` (format-only).
- One topic per commit; include the touched scope when relevant: `feat: add grid layout exercise`.
- PRs should list scope, verification steps (commands run, browsers checked), linked issues, and visuals for UI changes.
- Keep branches short-lived; prefer rebase to maintain a linear history.

## Workflow for New Exercises
- Copy the latest exercise as a template; increment folder numbers with zero-padding (e.g., `05-grid`).
- Define goals and acceptance checks in `tasks.md`; keep HTML/CSS minimal and focused on the lesson.
- Update `roadmap.md` and `README.md` indexes with links to the new unit.
