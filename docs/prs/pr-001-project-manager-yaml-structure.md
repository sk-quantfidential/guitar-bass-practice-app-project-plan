# PR-001: Add project-manager YAML structure with epics and deliverables

**Branch:** `feature/mvp-guitar-bass-practice-app`
**Base:** `main`
**Date:** 2026-03-03
**Author:** Stuart

## Summary

- Migrate from ad-hoc TODO tracking to structured `/project-manager` YAML planning
- Create `config.yaml`, 3 deliverables, and 10 epics covering all outstanding work from `android-kotlin/TODO.md`
- Add project documentation: expanded README, original Claude Code prompt, bass line curriculum reference

## Test plan

- [ ] Verify all epic YAML files parse correctly with `pm-validate-yaml.py`
- [ ] Confirm deliverable-to-epic references are consistent
- [ ] Confirm task `depends_on` references resolve within their milestones
- [ ] Run `/pm-status` to verify project status renders correctly

## Changes

### New files (17 files, +825 lines)

**Project configuration:**
- `config.yaml` — project code `GBP`, priority ordering: mvp-completion > ux-and-performance > documentation-and-debt

**Deliverables (3):**
- `deliverables/mvp-completion.yaml` — testing, data model, exercise workflow, offline
- `deliverables/ux-and-performance.yaml` — UI architecture, Material 3, accessibility, performance
- `deliverables/documentation-and-debt.yaml` — KDoc, ADRs, cleanup, static analysis

**Epics (10):**
| Epic | Title | Deliverable | Milestones | Tasks |
|------|-------|-------------|------------|-------|
| GBP-0001 | Testing & Stability | mvp-completion | 2 | 7 |
| GBP-0002 | Data Model & Storage Consistency | mvp-completion | 2 | 6 |
| GBP-0003 | Exercise Creation Workflow | mvp-completion | 1 | 3 |
| GBP-0004 | Offline Capabilities | mvp-completion | 1 | 3 |
| GBP-0005 | UI Architecture & Navigation | ux-and-performance | 2 | 6 |
| GBP-0006 | Material 3 & Theming | ux-and-performance | 1 | 3 |
| GBP-0007 | Accessibility | ux-and-performance | 1 | 4 |
| GBP-0008 | Memory & Rendering Performance | ux-and-performance | 2 | 6 |
| GBP-0009 | Documentation | documentation-and-debt | 1 | 3 |
| GBP-0010 | Technical Debt & Build Tooling | documentation-and-debt | 2 | 5 |

**Documentation:**
- `README.md` — expanded with full project overview, modules, tech stack, MVP scope, UI sketches
- `Claude-code-initial-kotline-app-prompt.md` — original Claude Code prompt preserved for reference
- `docs/playlists-ska-rocksteady-reggae-dancehall-bass.md` — curated bass line curriculum (ska, rocksteady, reggae, dancehall)

## Notes

All outstanding items from `android-kotlin/TODO.md` have been captured. Completed items (nested scrollable fix, UI refactoring) were excluded. Each task is scoped to a single commit per `/project-manager` conventions.
