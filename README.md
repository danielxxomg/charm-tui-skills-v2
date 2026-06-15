# Charm TUI Skills v2

OpenCode skills for the Charm ecosystem (Bubbletea v2, Lipgloss v2, Bubbles v2) — migrated from v1 API.

## Skills

| Skill | Description | Files |
|-------|-------------|-------|
| `bubbletea/` | TUI development with Elm architecture, dual-pane layouts, mouse/keyboard handling | 5 |
| `bubbletea-code-review/` | Code review patterns for Bubbletea TUI apps | 6 |
| `building-glamorous-tuis/` | Advanced TUI patterns with Charmbracelet ecosystem | 8 |

## Upstream Sources

These skills are forks from the following open-source projects:

| Skill | Upstream | Author | License |
|-------|----------|--------|---------|
| `bubbletea/` | [GGPrompts/TFE](https://github.com/GGPrompts/TFE) | @GGPrompts | MIT |
| `bubbletea-code-review/` | [existential-birds/beagle](https://github.com/existential-birds/beagle) | @existential-birds | MIT |
| `building-glamorous-tuis/` | [Dicklesworthstone/meta_skill](https://github.com/Dicklesworthstone/meta_skill) | @Dicklesworthstone | MIT |

## What Changed in v2 Migration

### API Changes (validated against official [UPGRADE_GUIDE_V2.md](https://github.com/charmbracelet/bubbletea/blob/main/UPGRADE_GUIDE_V2.md))

| v1 | v2 |
|----|-----|
| `github.com/charmbracelet/bubbletea` | `charm.land/bubbletea/v2` |
| `github.com/charmbracelet/lipgloss` | `charm.land/lipgloss/v2` |
| `github.com/charmbracelet/bubbles/*` | `charm.land/bubbles/v2/*` |
| `View() string` | `View() tea.View` + `tea.NewView()` |
| `tea.KeyMsg` (struct) | `tea.KeyPressMsg` (struct) |
| `msg.Type` | `msg.Code` |
| `tea.MouseMsg` (struct) | `tea.MouseMsg` (interface) + split types |
| `tea.MouseButtonLeft` | `tea.MouseLeft` |
| `tea.WithAltScreen()` | `view.AltScreen = true` |
| `tea.WithMouseCellMotion()` | `view.MouseMode = tea.MouseModeCellMotion` |

### New v2 Features Documented

- **Split Mouse Types**: `MouseClickMsg`, `MouseWheelMsg`, `MouseReleaseMsg`, `MouseMotionMsg`
- **View Fields**: `Cursor`, `ProgressBar`, `KeyboardEnhancements`, `ReportFocus`
- **Key Fields**: `ShiftedCode`, `BaseCode`, `IsRepeat`, `Keystroke()`

## Installation

```bash
# Clone to your skills directory
git clone https://github.com/danielxxomg/charm-tui-skills-v2.git ~/.agents/skills/charm-tui-skills-v2

# Or install individual skills via Skills CLI
npx skills add ggprompts/tfe@bubbletea
npx skills add existential-birds/beagle@bubbletea-code-review
npx skills add dicklesworthstone/meta_skill@building-glamorous-tuis
```

## Keeping Up-to-date with Upstream

```bash
# Fetch upstream changes
git fetch upstream-bubbletea
git fetch upstream-beagle
git fetch upstream-meta

# Merge upstream changes (resolve conflicts as needed)
git merge upstream-bubbletea/main --allow-unrelated-histories
```

## License

MIT — see individual skill files for details.
