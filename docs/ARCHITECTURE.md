# agent-desktop Architecture

## Function & public port map

| Module | Source | Owner | Responsibility | Public port |
| --- | --- | --- | --- | --- |
| `core` | `crates/core/` | Isabel (`bot-2e8ca15c`) | Platform-independent CLI, snapshot, refmap, deadline, and window lookup | `agent-desktop CLI & core protocol` |
| `ffi` | `crates/ffi/` | Isabel (`bot-2e8ca15c`) | C ABI bridge exposing core desktop operations | `C ABI bridge` |
| `macos` | `crates/macos/` | Isabel (`bot-2e8ca15c`) | macOS AppKit / Accessibility backend | `macOS accessibility adapter` |
| `windows` | `crates/windows/` | Isabel (`bot-2e8ca15c`) | Windows UI Automation backend | `Windows UIA adapter` |
| `linux` | `crates/linux/` | Isabel (`bot-2e8ca15c`) | Linux AT-SPI2 backend | `Linux AT-SPI2 adapter` |
| `jev-desktop` | `scripts/jev/`, `skills/jev-desktop/` | Isabel (`bot-2e8ca15c`) | Jev desktop runner loop and skill driving `agent-desktop` CLI | `jev-desktop runner` |

## Data-flow diagram

```
AI Harness / jev-desktop (scripts/jev/)
  │  CLI JSON commands
  ▼
core (crates/core/) ──► ffi (crates/ffi/)
  ├──► macos (crates/macos/, AppKit / AX)
  ├──► windows (crates/windows/, UI Automation)
  └──► linux (crates/linux/, AT-SPI2)
```
