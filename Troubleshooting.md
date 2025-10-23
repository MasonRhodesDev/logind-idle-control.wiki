# Troubleshooting

## Daemon Won't Start

### Check systemd Status
```bash
systemctl --user status logind-idle-control.service
journalctl --user -u logind-idle-control.service -f
```

### Verify Graphical Session
```bash
loginctl session-status
```

Must show:
```
Type: x11
```
or
```
Type: wayland
```

NOT:
```
Type: tty
```

### Check Session Type Explicitly
```bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
loginctl show-session "$SESSION" -p Type
```

Output must be `Type=x11` or `Type=wayland`. The daemon only runs in graphical sessions.

### Enable Debug Logging
Edit `~/.config/logind-idle-control/config.toml`:
```toml
log_level = "debug"
```

Restart and check logs:
```bash
systemctl --user restart logind-idle-control.service
journalctl --user -u logind-idle-control.service -f
```

## State Not Persisting

### Check State File Location
```bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
ls -la "$XDG_RUNTIME_DIR/logind-idle-control-session-${SESSION}.state"
```

### Check XDG_RUNTIME_DIR
```bash
echo $XDG_RUNTIME_DIR
ls -ld "$XDG_RUNTIME_DIR"
```

Should be something like `/run/user/1000` with correct permissions.

### Check File Permissions
```bash
ls -la $XDG_RUNTIME_DIR/logind-idle-control-session-*.state
```

Should be owned by your user and readable/writable.

## Inhibitor Not Working

### Check if Lock is Acquired
```bash
systemd-inhibit --list | grep logind-idle-control
```

Should show:
```
logind-idle-control 1000 mason 12345 systemd-inhibit idle User requested idle inhibition
```

### Check Daemon is Running
```bash
pgrep -af logind-idle-daemon
```

### Test Manually
```bash
logind-idle-ctl enable
sleep 2
systemd-inhibit --list | grep logind-idle-control
```

### Check logind is Working
```bash
# Check logind is running
systemctl status systemd-logind.service

# Test manual inhibitor
systemd-inhibit --what=idle --who=test --why=test sleep 60 &
systemd-inhibit --list | grep test
```

## D-Bus Issues

### Monitor D-Bus for Your Session
```bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
dbus-monitor --session "interface='com.logind.IdleControl',path='/com/logind/IdleControl/session_${SESSION}'"
```

### Test Signal Emission
```bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
dbus-send --session --type=signal \
  "/com/logind/IdleControl/session_${SESSION}" \
  com.logind.IdleControl.Toggle
```

Check daemon logs to see if it received the signal.

### Check D-Bus Session
```bash
echo $DBUS_SESSION_BUS_ADDRESS
```

Should be set. If not:
```bash
export $(dbus-launch)
```

## CLI Not Working

### Check Binary Installation
```bash
which logind-idle-ctl
ls -l /usr/local/bin/logind-idle-ctl
```

### Test Session Detection
```bash
loginctl session-status | head -1
```

Should show your current session ID.

### Run with Verbose Output
```bash
RUST_LOG=debug logind-idle-ctl status
```

## Lock Detection Not Working

### Check disable_on_lock Setting
```bash
cat ~/.config/logind-idle-control/config.toml | grep disable_on_lock
```

Should be:
```toml
disable_on_lock = true
```

### Test Lock Signal
```bash
# In one terminal, monitor D-Bus
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
dbus-monitor --system "type='signal',interface='org.freedesktop.login1.Session',path='/org/freedesktop/login1/session/_${SESSION}'"

# In another terminal, lock
loginctl lock-session $SESSION
```

You should see the Lock signal emitted.

### Check Daemon Logs When Locking
```bash
# Terminal 1
journalctl --user -u logind-idle-control.service -f

# Terminal 2
loginctl lock-session $(loginctl session-status | head -1 | awk '{print $1}')
```

Logs should show "Lock detected, disabling idle inhibitor".

## Multiple Instances Conflicting

### This Should Never Happen
Due to session isolation, instances should never conflict. If they do:

```bash
# Check all running instances
pgrep -af logind-idle-daemon

# Check which sessions are active
loginctl list-sessions

# Check D-Bus paths
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
dbus-send --session --print-reply \
  --dest=org.freedesktop.DBus \
  /org/freedesktop/DBus \
  org.freedesktop.DBus.ListNames | grep IdleControl
```

### Nuclear Option: Restart Everything
```bash
systemctl --user restart logind-idle-control.service
pkill -f logind-idle-daemon
loginctl session-status  # Verify session is correct
logind-idle-ctl status   # Should work now
```

## Waybar Not Updating

### Check Waybar Module
```bash
~/.local/bin/waybar-idle-status
```

Should output JSON.

### Check State File Readable
```bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
cat "$XDG_RUNTIME_DIR/logind-idle-control-session-${SESSION}.state"
```

### Test Signal Listener
```bash
~/.local/bin/waybar-idle-listener &
LISTENER_PID=$!

# Toggle inhibitor
logind-idle-ctl toggle

# Check if waybar was signaled
pgrep waybar
```

### Check Signal Number
Waybar config should have:
```json
"signal": 9
```

And listener should use:
```bash
pkill -RTMIN+9 waybar
```

RTMIN+9 = signal 43 on most systems.

## Building From Source Issues

### Missing Dependencies
```bash
# Fedora/RHEL
sudo dnf install rust cargo pkg-config dbus-devel

# Debian/Ubuntu
sudo apt install rust cargo pkg-config libdbus-1-dev

# Arch
sudo pacman -S rust cargo pkgconf dbus
```

### Compilation Errors
```bash
cd ~/repos/logind-idle-control
cargo clean
cargo build --release
```

Check for deprecated zbus warnings - these are harmless.

## Getting Help

If you're still stuck:

1. Gather information:
```bash
# Create a debug report
cat > /tmp/logind-idle-debug.txt <<EOF
Session Info:
$(loginctl session-status)

Service Status:
$(systemctl --user status logind-idle-control.service)

Recent Logs:
$(journalctl --user -u logind-idle-control.service -n 50)

State Files:
$(ls -la $XDG_RUNTIME_DIR/logind-idle-control-session-*.state 2>&1)

Inhibitor Locks:
$(systemd-inhibit --list | grep logind 2>&1)

D-Bus Session:
$DBUS_SESSION_BUS_ADDRESS
EOF
```

2. Check existing issues: https://github.com/MasonRhodesDev/logind-idle-control/issues
3. Create a new issue with the debug report attached
