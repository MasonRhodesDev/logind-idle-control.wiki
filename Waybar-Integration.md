# Waybar Integration

Real-world example using event-driven D-Bus monitoring.

## Script

`~/.config/waybar/scripts/logind-idle-monitor.sh`:

```bash
#!/bin/bash
set -euo pipefail

SESSION=$(loginctl session-status 2>/dev/null | head -1 | awk '{print $1}')
if [[ -z "$SESSION" ]]; then
    echo '{"text":"󰀦","tooltip":"No session detected","class":"error"}' 
    exit 1
fi

$HOME/.local/bin/logind-idle-control monitor 2>/dev/null | while IFS= read -r state; do
    if [[ "$state" == "1" ]]; then
        echo '{"text":"󰅶","tooltip":"Idle inhibitor: ACTIVE\nClick to disable","class":"enabled","alt":"enabled"}'
    else
        echo '{"text":"󰾪","tooltip":"Idle inhibitor: INACTIVE\nClick to enable","class":"disabled","alt":"disabled"}'
    fi
done
```

Make executable: `chmod +x ~/.config/waybar/scripts/logind-idle-monitor.sh`

## Waybar Config

`~/.config/waybar/config`:

```json
"custom/idle-inhibitor": {
    "format": "{}",
    "return-type": "json",
    "restart-interval": 3,
    "exec": "$HOME/.config/waybar/scripts/logind-idle-monitor.sh",
    "on-click": "$HOME/.local/bin/logind-idle-control toggle",
    "escape": false
}
```

## CSS

`~/.config/waybar/style.css`:

```css
#custom-idle-inhibitor {
    padding-left: 4px;
    padding-right: 4px;
    color: @foreground;
}

#custom-idle-inhibitor:hover {
    color: @accent;
}
```

Reload: `pkill -SIGUSR2 waybar`
