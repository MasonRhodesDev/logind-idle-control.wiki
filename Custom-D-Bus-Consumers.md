# Custom D-Bus Consumers

## D-Bus Interface Details

### Session Detection
```bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
OBJECT_PATH="/com/logind/IdleControl/session_${SESSION}"
```

### Control Signals (Emit to daemon)
```bash
# Enable
dbus-send --session --type=signal "$OBJECT_PATH" com.logind.IdleControl.Enable

# Disable
dbus-send --session --type=signal "$OBJECT_PATH" com.logind.IdleControl.Disable

# Toggle
dbus-send --session --type=signal "$OBJECT_PATH" com.logind.IdleControl.Toggle
```

### State Signal (Listen from daemon)
```bash
dbus-monitor --session "type='signal',interface='com.logind.IdleControl',member='StateChanged'"
```

## Rust Consumer Example

```rust
use zbus::{Connection, proxy};
use futures_util::StreamExt;

#[proxy(
    interface = "com.logind.IdleControl",
    default_service = "com.logind.IdleControl"
)]
trait IdleControl {
    #[zbus(signal)]
    fn state_changed(&self, enabled: bool) -> zbus::Result<()>;
}

async fn listen_state_changes(session_id: &str) -> anyhow::Result<()> {
    let connection = Connection::session().await?;
    let object_path = format!("/com/logind/IdleControl/session_{}", session_id);
    
    let proxy = IdleControlProxy::builder(&connection)
        .path(object_path)?
        .build()
        .await?;
    
    let mut stream = proxy.receive_state_changed().await?;
    
    while let Some(signal) = stream.next().await {
        let args = signal.args()?;
        println!("State changed: enabled={}", args.enabled);
    }
    
    Ok(())
}

// Emit control signal
async fn toggle_inhibitor(session_id: &str) -> anyhow::Result<()> {
    let connection = Connection::session().await?;
    let object_path = format!("/com/logind/IdleControl/session_{}", session_id);
    
    connection.emit_signal(
        None::<()>,
        &object_path,
        "com.logind.IdleControl",
        "Toggle",
        &(),
    ).await?;
    
    Ok(())
}
```

## Python Consumer Example

```python
#!/usr/bin/env python3
import os
import subprocess
from gi.repository import GLib
from pydbus import SessionBus

def get_session_id():
    result = subprocess.run(['loginctl', 'session-status'], 
                          capture_output=True, text=True)
    return result.stdout.split('\n')[0].strip()

def on_state_changed(enabled):
    status = "active" if enabled else "inactive"
    print(f"Idle inhibitor is now: {status}")
    # Do something with the state change
    subprocess.run(['notify-send', 'Idle Inhibitor', f'Status: {status}'])

session_id = get_session_id()
object_path = f"/com/logind/IdleControl/session_{session_id}"

bus = SessionBus()
proxy = bus.get("com.logind.IdleControl", object_path)

# Connect to StateChanged signal
proxy.onStateChanged = on_state_changed

# Keep running
loop = GLib.MainLoop()
loop.run()
```

## Shell Script Consumer

### Simple State Monitor

```bash
#!/bin/bash
SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
OBJECT_PATH="/com/logind/IdleControl/session_${SESSION}"

echo "Monitoring idle inhibitor state for session $SESSION..."

dbus-monitor --session "type='signal',interface='com.logind.IdleControl',path='${OBJECT_PATH}'" | \
while read -r line; do
    if echo "$line" | grep -q "boolean true"; then
        echo "[$(date)] Idle inhibitor ENABLED"
        notify-send "Idle Inhibitor" "Screen will stay awake"
    elif echo "$line" | grep -q "boolean false"; then
        echo "[$(date)] Idle inhibitor DISABLED"
        notify-send "Idle Inhibitor" "Normal idle behavior"
    fi
done
```

### Control Script

```bash
#!/bin/bash
# idle-control - CLI wrapper for logind-idle-control

SESSION=$(loginctl session-status | head -1 | awk '{print $1}')
OBJECT_PATH="/com/logind/IdleControl/session_${SESSION}"

case "$1" in
    enable)
        dbus-send --session --type=signal "$OBJECT_PATH" com.logind.IdleControl.Enable
        echo "Enabled idle inhibitor"
        ;;
    disable)
        dbus-send --session --type=signal "$OBJECT_PATH" com.logind.IdleControl.Disable
        echo "Disabled idle inhibitor"
        ;;
    toggle)
        dbus-send --session --type=signal "$OBJECT_PATH" com.logind.IdleControl.Toggle
        echo "Toggled idle inhibitor"
        ;;
    status)
        STATE_FILE="$XDG_RUNTIME_DIR/logind-idle-control-session-${SESSION}.state"
        if [[ -f "$STATE_FILE" ]] && [[ "$(cat "$STATE_FILE")" == "1" ]]; then
            echo "enabled"
        else
            echo "disabled"
        fi
        ;;
    *)
        echo "Usage: $0 {enable|disable|toggle|status}"
        exit 1
        ;;
esac
```

## C Example using GDBus

```c
#include <gio/gio.h>
#include <stdio.h>

static void on_state_changed(GDBusConnection *connection,
                             const gchar *sender_name,
                             const gchar *object_path,
                             const gchar *interface_name,
                             const gchar *signal_name,
                             GVariant *parameters,
                             gpointer user_data)
{
    gboolean enabled;
    g_variant_get(parameters, "(b)", &enabled);
    printf("State changed: %s\n", enabled ? "enabled" : "disabled");
}

int main(void)
{
    GDBusConnection *connection;
    GError *error = NULL;
    guint subscription_id;
    
    connection = g_bus_get_sync(G_BUS_TYPE_SESSION, NULL, &error);
    if (error) {
        g_printerr("Error connecting to D-Bus: %s\n", error->message);
        g_error_free(error);
        return 1;
    }
    
    // Get session ID (simplified)
    char object_path[256];
    snprintf(object_path, sizeof(object_path), 
             "/com/logind/IdleControl/session_2");  // Replace with actual session
    
    subscription_id = g_dbus_connection_signal_subscribe(
        connection,
        NULL,  // sender
        "com.logind.IdleControl",  // interface
        "StateChanged",  // member
        object_path,  // object path
        NULL,  // arg0
        G_DBUS_SIGNAL_FLAGS_NONE,
        on_state_changed,
        NULL,  // user_data
        NULL   // user_data_free_func
    );
    
    GMainLoop *loop = g_main_loop_new(NULL, FALSE);
    g_main_loop_run(loop);
    
    g_dbus_connection_signal_unsubscribe(connection, subscription_id);
    g_object_unref(connection);
    g_main_loop_unref(loop);
    
    return 0;
}
```

Compile with:
```bash
gcc -o idle-monitor idle-monitor.c $(pkg-config --cflags --libs gio-2.0)
```
