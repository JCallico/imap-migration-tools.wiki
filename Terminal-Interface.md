# Terminal Interface

Install and launch the beta full-screen interface:

```bash
pipx install "imap-migration-tools[tui]"
imap-tools
```

It provides one workspace for Configuration, Tools, Operation settings, History, and Output.

![IMAP Migration Tools terminal interface showing Configuration, Tools, Operation, History, and Output panels](https://raw.githubusercontent.com/wiki/JCallico/imap-migration-tools/images/tui-overview.jpg)

## Readiness guidance

Selecting an operation shows a floating status such as:

- `Ready to run`
- `Missing: source password or OAuth client ID`
- `Warning: destination deletion enabled`

The same centralized result controls the Run button, Tools marker, and missing-field highlights. Authentication choices
are alternatives; a password and OAuth client ID are not both required.

## Layout and keys

- Press `F1` for help and `F2` for the complete keyboard reference.
- Use `F5` to refresh and `F10` to quit.
- Drag visible separators to resize panels, or focus them with `Tab` and use the indicated arrow keys.
- Double-click a separator to reset it.
- Press `Alt+0` to reset the complete layout.

The interface adapts to narrow and medium terminals. In wide layouts, saved leading-divider positions are restored while
Output always consumes the remaining width.

## Terminal compatibility

```bash
imap-tools --display-mode ascii
```

ASCII mode uses portable borders and markers plus bold or reverse-video cues that do not depend on color. Set
`IMAP_TOOLS_DISPLAY_MODE=ascii` to persist it. Supported values are `auto`, `standard`, and `ascii`; `NO_COLOR` is
honored in every mode.

## Configuration and History

The form autosaves valid `.env` changes and reloads valid external edits. Invalid external files leave the form intact
and display an error.

History is shared across instances using the same user data directory. Another instance's active run remains hidden
until its summary and log are finalized. Refreshes preserve focus and the selected record when possible; if that record
is deleted elsewhere, an available replacement is selected and its log is displayed.

Destructive runs require typing `DELETE` before execution.
