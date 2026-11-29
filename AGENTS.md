# Agent Directives: React Native Template TypeScript Plus

Welcome to the resurrection and modernization workspace for `react-native-template-ts-plus`.

## Key Objectives
- Modernize the React Native template from legacy RN `0.70.7` to current stable React Native `0.87.x`.
- Preserve the template's signature developer experience:
  - TypeScript-first `src/` app shell with `~/` alias imports
  - MobX-State-Tree root store with persistence
  - React Navigation structure with typed routes
  - React Native Paper theming (light/dark/system auto-toggle)
  - React Native BootSplash startup flow & asset generator
  - Safe-area & keyboard-avoiding container components
  - Deep linking out-of-the-box
  - Version bump automation & generated project README

## Operating Principles
1. **Scaffold-First Rebuild**: Base the native template on official `@react-native-community/cli` scaffolding for React Native `0.87.x`.
2. **Java 17 Requirement**: Android builds must use Java 17 via `JAVA_HOME=/usr/lib/jvm/zulu-17`.
3. **Template Placeholders**: Preserve `HelloWorld` placeholder name across all template files.
4. **Preserve Decision History**: All architectural and package migration choices must be recorded in `docs/adr/`.
5. **No Regressions**: Verify changes with lint, TypeScript compilation, Jest testing, and local smoke app initialization.
6. **Agent Harness & Verification**: Use `./tools/harness/dev.sh` (documented in `.agents/skills/react-native-harness/SKILL.md`) for atomic environment startup (`ensure`), teardown, semantic UI inspection (`ui`), and Maestro automation (`flow`). Never run persistent background servers inside agent sessions.

<!-- Added by AGYIS-HARNESS -->

<!-- SPDX-License-Identifier: MIT -->

> Inherits universal invariants PSL-INV-001 through PSL-INV-008 from the active global Agyis plugin rules.

## Explicit Project Command Dictionary

_Explicit CLI palettes yield 10x lower human intervention rates:_

```bash
# ◆ Project Verification & Native Toolchain
yarn test                                      # Run complete project test suite
yarn version                                   # Execute version
yarn template:lint                             # Execute template:lint
yarn template:type-check                       # Execute template:type-check
yarn template:test                             # Execute template:test

# ◆ Project Verification & Agyis Quality Gates
agyis test --diff                              # Run fast targeted tests for uncommitted changes
agyis test --full                              # Run complete project verification suite
agyis audit aff                                # Audit architectural fitness, boundary & cycle compliance

# ◆ Environment Diagnostics, Auto-Healing & Hygiene
agyis doctor                                   # Audit 3-tier runtime matrix, hooks & DB port collisions
agyis status                                   # Print harness health, active hooks, horizon & telemetry
agyis clean                                    # Clean stale checkpoints, dead worktrees & scratchpads

# ◆ Skills, Rules, Role Playbooks & Cockpit Routing
agyis skills                                   # List installed modular skills & stack triggers
agyis rules --lint                             # Lint workspace skills and rules for echoes
agyis agents                                   # List 9 1x-quota role playbooks (0 custom .md agents)
agyis agents prompt <role>                     # Print [AGYIS-ROLE: <role>] Turn-0 prompt for built-in self/research
agyis subagents --liveness                     # Inspect active subagents & heartbeat liveness
agyis cockpit status                           # Print flight deck status, runway tokens & git state
agyis router <workflow>                        # Display dynamic subagent router briefing & payload
agyis checkpoint status                        # Check pre-compaction state capture & horizon status
agyis crosstalk status                         # Check inbound crosstalk baton, active hops & surface
agyis crosstalk list                           # List Desktop & CLI peer conversations across projects

# ◆ Remote Operations & Empirical Telemetry
agyis remote exec <target> "<cmd>"             # Multiplexed SSH with login-shell promotion
agyis remote script <target> <file>            # Stdin script streaming (zero disk footprint)
agyis remote triage <target>                   # Compact (<2KB) multi-component health report
agyis sync                                     # Bi-directional telemetry synchronization
```

<!-- End AGYIS-HARNESS -->
