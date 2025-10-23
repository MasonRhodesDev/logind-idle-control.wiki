# Waybar Integration

## Overview
Waybar can integrate with logind-idle-control using D-Bus listeners or polling the state file.

## Method 1: D-Bus Listener (Real-time)

### Using dbus-monitor

Create `~/.local/bin/waybar-idle-listener`:

```bash
#!/bin/bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
OBJECT_PATH="/com/logind/IdleControl/session_${SESSION}"

dbus-monitor --session "type='signal',interface='com.logind.IdleControl',path='${OBJECT_PATH}'" 2>/dev/null | \
while read -r line; do
    if echo "$line" | grep -q "member=StateChanged"; then
        pkill -RTMIN+9 waybar
    fi
done
```

Make it executable:
```bash
chmod +x ~/.local/bin/waybar-idle-listener
```

### Waybar Config

`~/.config/waybar/config`:
```json
{
    "modules-left": ["custom/idle-inhibitor"],
    
    "custom/idle-inhibitor": {
        "format": "{}",
        "return-type": "json",
        "interval": "once",
        "signal": 9,
        "exec": "~/.local/bin/waybar-idle-status",
        "on-click": "logind-idle-ctl toggle"
    }
}
```

### Status Script

Create `~/.local/bin/waybar-idle-status`:

```bash
#!/bin/bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
STATE_FILE="$XDG_RUNTIME_DIR/logind-idle-control-session-${SESSION}.state"

if [[ -f "$STATE_FILE" ]] && [[ "$(cat "$STATE_FILE")" == "1" ]]; then
    echo '{"text": "󰅶", "class": "active", "tooltip": "Idle inhibitor active"}'
else
    echo '{"text": "󰾪", "class": "inactive", "tooltip": "Idle inhibitor inactive"}'
fi
```

Make it executable:
```bash
chmod +x ~/.local/bin/waybar-idle-status
```

### Autostart Listener

Add to Hyprland config (`~/.config/hypr/hyprland.conf`):
```
exec-once = ~/.local/bin/waybar-idle-listener
```

Or add to sway config (`~/.config/sway/config`):
```
exec ~/.local/bin/waybar-idle-listener
```

## Method 2: Polling (Simple)

If you don't want to run a background listener, just poll the state file:

```json
{
    "custom/idle-inhibitor": {
        "format": "{}",
        "return-type": "json",
        "interval": 5,
        "exec": "~/.local/bin/waybar-idle-status",
        "on-click": "logind-idle-ctl toggle"
    }
}
```

## Styling

`~/.config/waybar/style.css`:
```css
#custom-idle-inhibitor.active {
    color: #a6e3a1;
    background: rgba(166, 227, 161, 0.1);
    padding: 0 10px;
}

#custom-idle-inhibitor.inactive {
    color: #585b70;
    padding: 0 10px;
}

#custom-idle-inhibitor:hover {
    background: rgba(255, 255, 255, 0.1);
}
```

## Icons

The example uses nerd font icons:
- `󰅶` (U+F0176) - Eye open (active)
- `󰾪` (U+F0FEA) - Eye closed (inactive)

You can use any icons you prefer. Common alternatives:
- `☕` / `🚫` - Coffee cup / No symbol
- `🌙` / `☀️` - Moon / Sun
- Custom icons from your icon theme
