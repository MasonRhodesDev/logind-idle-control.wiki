# logind-idle-control Wiki

Per-session systemd-logind idle inhibitor control with D-Bus interface.

## Quick Links
- [Waybar Integration](Waybar-Integration)
- [AGS Integration](AGS-Integration)
- [Custom D-Bus Consumers](Custom-D-Bus-Consumers)
- [Multi-Session Setup](Multi-Session-Setup)
- [Troubleshooting](Troubleshooting)

## Overview
This daemon provides per-GUI-session idle inhibition control through systemd-logind's native D-Bus API. Each graphical session (TTY) gets its own isolated daemon instance.

## D-Bus Interface
- **Object Path:** `/com/logind/IdleControl/session_<SESSION_ID>`
- **Interface:** `com.logind.IdleControl`
- **Control Signals:** Enable, Disable, Toggle
- **State Signal:** StateChanged(boolean)

## Key Features
- 🎯 Per-session isolation - Each GUI session has independent control
- ✨ Native systemd-logind integration via D-Bus
- 📡 Event-driven D-Bus interface
- 💾 Session-specific persistent state
- 🔒 Auto-disable on screen lock (configurable)