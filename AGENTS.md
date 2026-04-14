# AGENTS.md - spec-kit-krakenApp

## Project Type

SpecKit (speckit) spec-driven development project using GitHub Copilot integration (v0.6.3.dev0).

## Workflow Phases

The feature development workflow follows this order:

1. `/speckit.constitution` - Define project principles (one-time setup)
2. `/speckit.specify` - Create feature specification from user description
3. `/speckit.clarify` - Resolve spec ambiguities
4. `/speckit.plan` - Generate technical implementation plan
5. `/speckit.tasks` - Generate dependency-ordered task list
6. `/speckit.implement` - Execute implementation plan

## Feature Structure

All feature work lives under `specs/<prefix>-<name>/`:

```
specs/<feature>/
├── spec.md          # Feature specification (WHAT users need)
├── plan.md          # Implementation plan (HOW - tech stack, structure)
├── tasks.md         # Executable task list
├── research.md      # Technical decisions and research
├── data-model.md    # Entity definitions
├── quickstart.md    # Integration test scenarios
└── contracts/       # Interface contracts
```

## Key Scripts

| Script | Purpose |
|--------|---------|
| `.specify/scripts/bash/check-prerequisites.sh --json` | Validate feature state, returns FEATURE_DIR and AVAILABLE_DOCS |
| `.specify/scripts/bash/setup-plan.sh --json` | Initialize plan.md from template |
| `.specify/scripts/bash/update-agent-context.sh copilot` | Update Copilot context after design phases |

## Extension Hooks

The git extension is installed and auto-executes at each phase boundary:
- `before_specify`: Creates feature branch (mandatory)
- `before_*`: Auto-commits before plan/tasks/implement (optional)
- `after_*`: Auto-commits after each phase (optional)

All hooks defined in `.specify/extensions.yml`.

## Constitution

Project principles live in `.specify/memory/constitution.md`. This template must be filled before starting any features. The constitution gates Phase 0 research in the planning workflow.

## Important Conventions

- Use `--json` flag when scripts need parseable output
- Single quotes in script args: escape as `'I'\''m Groot'`
- Tasks use strict format: `- [ ] T001 [P] [US1] Description with file path`
- Maximum 3 `[NEEDS CLARIFICATION]` markers per spec
- User stories must be independently testable (MVP slices)
- Success criteria must be measurable and technology-agnostic

## VS Code Settings

Relevant prompt files recommended by VS Code (`.vscode/settings.json`):
- `speckit.constitution`
- `speckit.specify`
- `speckit.plan`
- `speckit.tasks`
- `speckit.implement`

Terminal auto-approve enabled for:
- `.specify/scripts/bash/`
- `.specify/scripts/powershell/`
