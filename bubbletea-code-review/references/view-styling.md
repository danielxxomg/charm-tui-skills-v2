# View & Styling

## View Function

### 1. View Must Be Pure

```go
// BAD - side effects
func (m Model) View() tea.View {
    m.lastRender = time.Now()  // mutation!
    log.Println("rendering")    // I/O!
    return tea.NewView("...")
}

// GOOD - pure function
func (m Model) View() tea.View {
    if m.loading {
        return tea.NewView(m.spinner.View() + " Loading...")
    }
    return tea.NewView(m.renderContent())
}
```

### 2. Handle Loading/Error States

```go
func (m Model) View() tea.View {
    if m.err != nil {
        return tea.NewView(errorStyle.Render(fmt.Sprintf("Error: %v", m.err)))
    }
    if m.loading {
        return tea.NewView(m.spinner.View() + " Loading...")
    }
    return tea.NewView(m.renderContent())
}
```

### 3. Compose Views Cleanly

```go
func (m Model) View() tea.View {
    var b strings.Builder

    b.WriteString(m.renderHeader())
    b.WriteString("\n")
    b.WriteString(m.renderContent())
    b.WriteString("\n")
    b.WriteString(m.renderFooter())

    return tea.NewView(b.String())
}
```

## Lipgloss Styling

### 1. Define Styles at Package Level

```go
// BAD - created every render
func (m Model) View() tea.View {
    style := lipgloss.NewStyle().Bold(true)
    return tea.NewView(style.Render("Hello"))
}

// GOOD - defined once
var (
    titleStyle = lipgloss.NewStyle().
        Bold(true).
        Foreground(lipgloss.Color("205"))

    itemStyle = lipgloss.NewStyle().
        PaddingLeft(2)
)

func (m Model) View() tea.View {
    return tea.NewView(titleStyle.Render("Hello"))
}
```

### 2. Use Color Palette

```go
// Define a consistent color palette
var (
    colorPrimary   = lipgloss.Color("205")  // magenta
    colorSecondary = lipgloss.Color("241")  // gray
    colorSuccess   = lipgloss.Color("78")   // green
    colorError     = lipgloss.Color("196")  // red
)

var (
    titleStyle = lipgloss.NewStyle().Foreground(colorPrimary)
    errorStyle = lipgloss.NewStyle().Foreground(colorError)
)
```

### 3. Adaptive Colors for Themes

```go
var (
    // Adaptive colors work with light and dark terminals
    subtle    = lipgloss.AdaptiveColor{Light: "#D9DCCF", Dark: "#383838"}
    highlight = lipgloss.AdaptiveColor{Light: "#874BFD", Dark: "#7D56F4"}
)

var titleStyle = lipgloss.NewStyle().
    Foreground(highlight).
    Background(subtle)
```

### 4. Responsive Width

```go
func (m Model) View() tea.View {
    // Adjust style based on window width
    doc := lipgloss.NewStyle().
        Width(m.width).
        MaxWidth(m.width)

    return tea.NewView(doc.Render(m.content))
}
```

### 5. Layout with Place and Join

```go
func (m Model) View() tea.View {
    // Horizontal join
    row := lipgloss.JoinHorizontal(
        lipgloss.Top,
        leftPanel.Render(m.menu),
        rightPanel.Render(m.content),
    )

    // Vertical join
    return tea.NewView(lipgloss.JoinVertical(
        lipgloss.Left,
        m.header(),
        row,
        m.footer(),
    ))
}

// Center content
func (m Model) View() tea.View {
    return tea.NewView(lipgloss.Place(
        m.width, m.height,
        lipgloss.Center, lipgloss.Center,
        m.content,
    ))
}
```

### 6. Borders and Padding

```go
var boxStyle = lipgloss.NewStyle().
    Border(lipgloss.RoundedBorder()).
    BorderForeground(lipgloss.Color("63")).
    Padding(1, 2).
    Margin(1)

var selectedStyle = lipgloss.NewStyle().
    Border(lipgloss.DoubleBorder()).
    BorderForeground(lipgloss.Color("205"))
```

## Common Patterns

### Selected Item Highlighting

```go
func (m Model) renderItems() string {
    var b strings.Builder
    for i, item := range m.items {
        cursor := "  "
        if i == m.cursor {
            cursor = "▸ "
        }

        style := itemStyle
        if i == m.cursor {
            style = selectedStyle
        }

        b.WriteString(style.Render(cursor + item.Title))
        b.WriteString("\n")
    }
    return b.String()
}
```

### Help Footer

```go
func (m Model) helpView() string {
    return helpStyle.Render("↑/↓: navigate • enter: select • q: quit")
}

// Or use the help bubble
import "charm.land/bubbles/v2/help"

func (m Model) View() tea.View {
    return tea.NewView(m.content + "\n" + m.help.View(m.keys))
}
```

### Status Bar

```go
var statusStyle = lipgloss.NewStyle().
    Background(lipgloss.Color("235")).
    Foreground(lipgloss.Color("255")).
    Padding(0, 1)

func (m Model) statusBar() string {
    status := fmt.Sprintf("Items: %d | Selected: %d", len(m.items), len(m.selected))
    return statusStyle.Width(m.width).Render(status)
}
```

## View Fields Checklist

The `tea.View` struct supports declarative terminal feature configuration. Set these fields on the `v` returned by `View()`:

### Cursor

Control cursor appearance declaratively. No need to emit ANSI escape sequences.

```go
func (m model) View() tea.View {
    var v tea.View
    v.SetContent(m.render())
    v.Cursor = &tea.Cursor{
        X:     m.cursorX,
        Y:     m.cursorY,
        Shape: tea.CursorBlock,   // Block, Underline, BlinkingBlock, etc.
        Color: lipgloss.AdaptiveColor{Light: "#000", Dark: "#fff"},
        Blink: true,
    }
    return v
}
```

**Terminal support**: Cursor shape/blink requires a terminal that supports DECSCUSR sequences (most modern terminals — iTerm2, kitty, WezTerm, Alacritty, Windows Terminal).

### ProgressBar

Show a native terminal progress bar via OSC sequence — visible in the terminal window title/icon, not in the TUI itself.

```go
func (m model) View() tea.View {
    var v tea.View
    v.SetContent(m.render())
    v.ProgressBar = &tea.ProgressBar{
        Percent: int(float64(m.done) / float64(m.total) * 100),
    }
    return v
}
```

**Terminal support**: Requires OSC 9;4 sequence support. Works in iTerm2, kitty, WezTerm, Konsole. Not supported in Windows Terminal or Alacritty (as of 2025).

### KeyboardEnhancements

Enable the Kitty keyboard protocol for richer key event information. Enables `ShiftedCode`, `BaseCode`, `IsRepeat`, and more modifier-aware key handling.

```go
func (m model) View() tea.View {
    var v tea.View
    v.SetContent(m.render())
    v.KeyboardEnhancements = tea.KeyboardEnhancements{
        DisambiguateEscapeCodes: true,
        ReportEventTypes:        true,
        ReportAlternateKeys:     true,
    }
    return v
}
```

**Terminal support**: Kitty, WezTerm, foot, Ghostty, and any terminal implementing the Kitty keyboard protocol. Unsupported terminals fall back gracefully — enriched key fields return zero values.

### ReportFocus

Receive `tea.FocusMsg` and `tea.BlurMsg` when the terminal gains or loses focus. Useful for pausing/resuming animations or timers.

```go
func (m model) View() tea.View {
    var v tea.View
    v.SetContent(m.render())
    v.ReportFocus = true
    return v
}

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg.(type) {
    case tea.FocusMsg:
        m.paused = false
    case tea.BlurMsg:
        m.paused = true
    }
    return m, nil
}
```

**Terminal support**: Requires focus event reporting (DECSET 1004). Supported in most modern terminals.

### Reference: Remaining View Fields

| Field | Type | Purpose |
|-------|------|---------|
| `WindowTitle` | `string` | Sets the terminal window title dynamically |
| `ForegroundColor` | `lipgloss.TerminalColor` | Sets the default terminal foreground color |
| `BackgroundColor` | `lipgloss.TerminalColor` | Sets the default terminal background color |
| `DisableBracketedPasteMode` | `bool` | Disables bracketed paste mode (useful for non-interactive output) |
| `OnMouse` | `func(MouseMsg) bool` | Registers a mouse event callback (alternative to handling in Update) |

## Anti-Patterns

### 1. ANSI Codes Instead of Lipgloss

```go
// BAD - raw ANSI
func (m Model) View() tea.View {
    return tea.NewView("\033[1;31mError\033[0m")
}

// GOOD - Lipgloss
var errorStyle = lipgloss.NewStyle().Bold(true).Foreground(lipgloss.Color("196"))
func (m Model) View() tea.View {
    return tea.NewView(errorStyle.Render("Error"))
}
```

### 2. Hardcoded Dimensions

```go
// BAD - ignores terminal size
var boxStyle = lipgloss.NewStyle().Width(80)

// GOOD - responsive
func (m Model) renderBox() string {
    return boxStyle.Width(m.width - 4).Render(m.content)
}
```

## Review Questions

1. Is View a pure function with no side effects?
2. Are styles defined once, not in View?
3. Are colors using AdaptiveColor for light/dark themes?
4. Is layout responsive to WindowSizeMsg?
5. Are lipgloss.Join/Place used for layout composition?
