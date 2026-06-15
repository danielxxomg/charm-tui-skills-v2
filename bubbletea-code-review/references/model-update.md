# Model & Update

## Model Design

### 1. Model Must Implement tea.Model

```go
type Model struct {
    // State
    items    []Item
    cursor   int
    selected map[int]struct{}

    // Dimensions (for responsive layout)
    width  int
    height int

    // Sub-components
    list     list.Model
    viewport viewport.Model

    // Error state
    err error
}

// Verify interface implementation
var _ tea.Model = (*Model)(nil)
```

### 2. Init Returns Initial Command

```go
// BAD - blocking operation
func (m Model) Init() tea.Cmd {
    data := loadData()  // blocks!
    return nil
}

// GOOD - async via command
func (m Model) Init() tea.Cmd {
    return tea.Batch(
        loadDataCmd(),
    )
}
```

## Update Patterns

### 1. Switch on Message Type

```go
func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyPressMsg:
        return m.handleKey(msg)
    case tea.WindowSizeMsg:
        m.width = msg.Width
        m.height = msg.Height
        return m, nil
    case dataLoadedMsg:
        m.items = msg.items
        return m, nil
    case errMsg:
        m.err = msg.err
        return m, nil
    }
    return m, nil
}
```

### 2. Always Handle WindowSizeMsg

```go
// BAD - ignores window size
func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    // no WindowSizeMsg handling
}

// GOOD
case tea.WindowSizeMsg:
    m.width = msg.Width
    m.height = msg.Height
    // Update sub-components
    m.viewport.Width = msg.Width
    m.viewport.Height = msg.Height - 4  // reserve for header/footer
    return m, nil
```

### 3. Key Handling with key.Matches

```go
// BAD - string comparison
case tea.KeyPressMsg:
    if msg.String() == "q" {
        return m, tea.Quit
    }

// GOOD - use key bindings
type keyMap struct {
    Quit key.Binding
    Up   key.Binding
    Down key.Binding
}

var keys = keyMap{
    Quit: key.NewBinding(
        key.WithKeys("q", "ctrl+c"),
        key.WithHelp("q", "quit"),
    ),
    Up: key.NewBinding(
        key.WithKeys("up", "k"),
        key.WithHelp("↑/k", "up"),
    ),
}

case tea.KeyPressMsg:
    switch {
    case key.Matches(msg, keys.Quit):
        return m, tea.Quit
    case key.Matches(msg, keys.Up):
        m.cursor--
    }
```

### 4. Sub-Component Updates

```go
func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    var cmds []tea.Cmd

    // Update sub-components
    var cmd tea.Cmd
    m.list, cmd = m.list.Update(msg)
    cmds = append(cmds, cmd)

    m.viewport, cmd = m.viewport.Update(msg)
    cmds = append(cmds, cmd)

    // Handle our own messages
    switch msg := msg.(type) {
    case tea.KeyPressMsg:
        // ...
    }

    return m, tea.Batch(cmds...)
}
```

### 5. Mouse Handling with Split Types (v2)

```go
// GOOD — use specific mouse types
func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.MouseClickMsg:
        if msg.Button == tea.MouseLeft {
            return m.handleClick(msg.X, msg.Y)
        }
    case tea.MouseWheelMsg:
        if msg.Button == tea.MouseWheelUp {
            m.scroll--
        }
    case tea.MouseMotionMsg:
        m.hoverX, m.hoverY = msg.X, msg.Y
    }
    return m, nil
}

// BAD — generic MouseMsg with msg.Mouse()
// case tea.MouseMsg:
//     mouse := msg.Mouse()
//     switch mouse.Button { ... }
```

## Commands

### 1. Commands Return Messages

```go
// Command that performs I/O
func fetchItemsCmd(url string) tea.Cmd {
    return func() tea.Msg {
        resp, err := http.Get(url)
        if err != nil {
            return errMsg{err}
        }
        defer resp.Body.Close()

        var items []Item
        json.NewDecoder(resp.Body).Decode(&items)
        return itemsFetchedMsg{items}
    }
}
```

### 2. Tick Commands for Animation

```go
type tickMsg time.Time

func tickCmd() tea.Cmd {
    return tea.Tick(time.Millisecond*100, func(t time.Time) tea.Msg {
        return tickMsg(t)
    })
}

case tickMsg:
    m.frame++
    return m, tickCmd()  // schedule next tick
```

### 3. Batch Multiple Commands

```go
// BAD - returns only last command
func (m Model) Init() tea.Cmd {
    loadConfig()
    return loadData()  // loadConfig result lost!
}

// GOOD - batch them
func (m Model) Init() tea.Cmd {
    return tea.Batch(
        loadConfigCmd(),
        loadDataCmd(),
        startSpinnerCmd(),
    )
}
```

## Anti-Patterns

### 1. Side Effects in View

```go
// BAD
func (m Model) View() tea.View {
    log.Printf("rendering")  // side effect!
    m.renderCount++          // mutation!
    return tea.NewView("...")
}

// GOOD - View is pure
func (m Model) View() tea.View {
    return tea.NewView("...")
}
```

### 2. Blocking in Update

```go
// BAD
func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    time.Sleep(2 * time.Second)  // freezes UI!
    return m, nil
}

// GOOD - use commands for delays
return m, tea.Tick(2*time.Second, func(t time.Time) tea.Msg {
    return delayCompleteMsg{}
})
```

## Key Field Reference (v2)

`tea.KeyPressMsg` includes enriched key information beyond `String()` and `Code`. Available when `KeyboardEnhancements` is enabled in View:

```go
func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyPressMsg:
        // Enriched key fields (requires KeyboardEnhancements)
        shifted := msg.ShiftedCode  // 'B' when Shift+b pressed, same as Code otherwise
        base := msg.BaseCode        // key on US PC-101 layout — 'b' regardless of modifiers

        // Detect held-key repeats
        if msg.IsRepeat {
            return m, nil  // ignore auto-repeating keys
        }

        // Full keystroke descriptor (always includes modifier info)
        ks := msg.Keystroke()
        log.Printf("keystroke: %s", ks)

        // Traditional key handling still works
        switch msg.String() {
        case "q", "ctrl+c":
            return m, tea.Quit
        }
    }
    return m, nil
}
```

| Field / Method | Type | Description |
|----------------|------|-------------|
| `msg.ShiftedCode` | `tea.KeyCode` | Key code with Shift applied. Pressing Shift+a gives the code for 'A'. |
| `msg.BaseCode` | `tea.KeyCode` | Key code on a US PC-101 layout, ignoring modifiers. Always 'a' for the A key regardless of Shift, Ctrl, or international layout. |
| `msg.IsRepeat` | `bool` | `true` if this key event is an auto-repeat from holding the key down. Filter these out for one-shot actions like navigation. |
| `msg.Keystroke()` | `string` | Full keystroke descriptor string including modifier information. Similar to `String()` but always includes modifier context. |

> **Requires**: `KeyboardEnhancements` in View (Kitty keyboard protocol). Unsupported terminals fall back gracefully — these fields return zero values.

## Review Questions

1. Does Init return a command for initial I/O?
2. Does Update handle all relevant message types?
3. Is WindowSizeMsg handled for responsive layout?
4. Are key bindings using key.Matches?
5. Are sub-component updates propagated correctly?
6. Are commands used for all async/I/O operations?
7. **Mouse (v2)**: Are split mouse types used (`tea.MouseClickMsg`, `tea.MouseWheelMsg`, etc.) instead of generic `tea.MouseMsg` with `msg.Mouse()`?
