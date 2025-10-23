# Multi-Session Setup

## Overview
logind-idle-control automatically handles multiple GUI sessions. Each session gets its own isolated daemon instance through systemd's `graphical-session.target`.

## How It Works

```
User on TTY1 (logs in via GDM/SDDM):
  → Session ID: 2
  → Type: wayland
  → D-Bus path: /com/logind/IdleControl/session_2
  → State file: $XDG_RUNTIME_DIR/logind-idle-control-session-2.state
  → systemd service instance: logind-idle-control.service

Same user on TTY2 (switches with Ctrl+Alt+F2, logs in again):
  → Session ID: 3
  → Type: wayland
  → D-Bus path: /com/logind/IdleControl/session_3
  → State file: $XDG_RUNTIME_DIR/logind-idle-control-session-3.state
  → systemd service instance: logind-idle-control.service (separate process)

Both instances run independently!
```

## Practical Example

### Scenario 1: Multi-Monitor Workstation

```bash
# TTY1 - Main work session
$ loginctl session-status
2 - mason (1000)
  Since: Wed 2024-10-23 08:00:00 EDT; 2h ago
  Leader: 1234 (Hyprland)
  Seat: seat0; vc1
  Display: :0
  Type: wayland

$ logind-idle-ctl enable
Idle inhibitor enabled

$ systemd-inhibit --list | grep logind
logind-idle-control 1000 mason 5678 systemd-inhibit idle User requested idle inhibition

# TTY2 - Secondary session for testing
# (Press Ctrl+Alt+F2, log in)
$ loginctl session-status
3 - mason (1000)
  Since: Wed 2024-10-23 10:15:00 EDT; 5min ago
  Leader: 9012 (Hyprland)
  Seat: seat0; vc2
  Display: :1
  Type: wayland

$ logind-idle-ctl status
disabled  # Completely independent from TTY1!

$ logind-idle-ctl enable
Idle inhibitor enabled

$ systemd-inhibit --list | grep logind
logind-idle-control 1000 mason 5678 systemd-inhibit idle User requested idle inhibition  # TTY1
logind-idle-control 1000 mason 9345 systemd-inhibit idle User requested idle inhibition  # TTY2
```

### Scenario 2: Multi-User System

```bash
# User 1 on TTY1
user1@host:~$ loginctl session-status
2 - user1 (1000)
user1@host:~$ logind-idle-ctl enable

# User 2 on TTY2
user2@host:~$ loginctl session-status
4 - user2 (1001)
user2@host:~$ logind-idle-ctl disable

# Different users, different sessions, completely isolated
```

## Verification Commands

### Check All Active Sessions
```bash
loginctl list-sessions
```

Output:
```
SESSION  UID USER  SEAT  LEADER CLASS   TTY IDLE SINCE
      2 1000 mason seat0   1234 user    -   no   -
      3 1000 mason seat0   9012 user    -   no   -
```

### Check Which Session You're In
```bash
loginctl session-status
```

### Check All Running Daemon Instances
```bash
pgrep -af logind-idle-daemon
```

Output:
```
5677 /usr/local/bin/logind-idle-daemon  # Session 2
9344 /usr/local/bin/logind-idle-daemon  # Session 3
```

### Check All Inhibitor Locks
```bash
systemd-inhibit --list | grep logind
```

### Check State Files
```bash
ls -la $XDG_RUNTIME_DIR/logind-idle-control-session-*.state
```

Output:
```
-rw-r--r-- 1 mason mason 1 Oct 23 10:00 logind-idle-control-session-2.state
-rw-r--r-- 1 mason mason 1 Oct 23 10:15 logind-idle-control-session-3.state
```

## systemd Service Scope

The magic happens in the service file:

```ini
[Unit]
PartOf=graphical-session.target
After=graphical-session.target

[Install]
WantedBy=graphical-session.target
```

`graphical-session.target` is started **per graphical session**, not per user. This means:
- Each TTY with a GUI gets its own instance
- SSH sessions don't trigger it (no GUI)
- TTY sessions without GUI don't trigger it

## Waybar Per-Session

Each waybar instance automatically detects its session:

```bash
# Waybar on TTY1 reads:
$XDG_RUNTIME_DIR/logind-idle-control-session-2.state

# Waybar on TTY2 reads:
$XDG_RUNTIME_DIR/logind-idle-control-session-3.state
```

The `waybar-idle-status` script automatically detects the correct session:
```bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
```

## Lock Detection Per-Session

When you lock TTY1, only TTY1's inhibitor is disabled:

```bash
# On TTY1
$ loginctl lock-session 2

# TTY1's daemon receives Lock signal from /org/freedesktop/login1/session/_32
# Only TTY1's inhibitor is disabled

# TTY2 is unaffected - continues running with whatever state it had
```

## Common Use Cases

### Gaming on TTY1, Work on TTY2
```bash
# TTY1 - Gaming
$ logind-idle-ctl enable  # Keep screen awake during gaming

# TTY2 - Work
$ logind-idle-ctl disable  # Allow normal idle behavior

# Switch between them with Ctrl+Alt+F1 and Ctrl+Alt+F2
```

### Testing Configuration Changes
```bash
# TTY1 - Production environment
$ logind-idle-ctl enable

# TTY2 - Test new config
$ vim ~/.config/logind-idle-control/config.toml
$ systemctl --user restart logind-idle-control.service
$ logind-idle-ctl status  # Test without affecting TTY1
```

## Troubleshooting Multi-Session

### Sessions Sharing State?
**This should never happen.** If it does:

```bash
# Check if sessions are truly different
loginctl show-session $SESSION -p Id,Type,Leader

# Check state file paths
ls -la $XDG_RUNTIME_DIR/logind-idle-control-session-*.state

# Check daemon processes
ps aux | grep logind-idle-daemon
```

### Daemon Not Starting on Second Session
```bash
# Check session type
loginctl show-session $SESSION -p Type
# Must be Type=x11 or Type=wayland

# Check systemd service
systemctl --user status logind-idle-control.service

# Check logs
journalctl --user -u logind-idle-control.service -b
```
