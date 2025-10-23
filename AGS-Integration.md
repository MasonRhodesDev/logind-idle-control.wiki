# AGS (Aylur's GTK Shell) Integration

## Overview
AGS can integrate with logind-idle-control using GLib D-Bus bindings for real-time state updates.

## TypeScript Service Module

Create `~/.config/ags/services/idle-inhibitor.ts`:

```typescript
import GLib from 'gi://GLib';
import Gio from 'gi://Gio';

// Get current session ID
function getSessionId(): string {
    const [ok, stdout] = GLib.spawn_command_line_sync('loginctl session-status');
    if (!ok) return '';
    
    const output = new TextDecoder().decode(stdout);
    const match = output.match(/^(\d+)/);
    return match ? match[1] : '';
}

const SESSION_ID = getSessionId();
const DBUS_PATH = `/com/logind/IdleControl/session_${SESSION_ID}`;
const STATE_FILE = `${GLib.get_user_runtime_dir()}/logind-idle-control-session-${SESSION_ID}.state`;

class IdleInhibitor extends Service {
    static {
        Service.register(
            this,
            { 'state-changed': ['boolean'] },
            { 'enabled': ['boolean', 'r'] }
        );
    }

    #enabled = false;
    #connection = null;

    get enabled() {
        return this.#enabled;
    }

    constructor() {
        super();
        this.#loadState();
        this.#setupDbus();
    }

    #loadState() {
        try {
            const [ok, contents] = GLib.file_get_contents(STATE_FILE);
            if (ok) {
                this.#enabled = new TextDecoder().decode(contents).trim() === '1';
            }
        } catch (e) {
            console.error('Failed to load state:', e);
        }
    }

    #setupDbus() {
        try {
            this.#connection = Gio.bus_get_sync(Gio.BusType.SESSION, null);
            
            this.#connection.signal_subscribe(
                null,
                'com.logind.IdleControl',
                'StateChanged',
                DBUS_PATH,
                null,
                Gio.DBusSignalFlags.NONE,
                (connection, sender, path, iface, signal, params) => {
                    const enabled = params.get_child_value(0).get_boolean();
                    this.#enabled = enabled;
                    this.emit('state-changed', enabled);
                    this.notify('enabled');
                }
            );
        } catch (e) {
            console.error('Failed to setup D-Bus:', e);
        }
    }

    toggle() {
        Utils.execAsync(['logind-idle-ctl', 'toggle']).catch(console.error);
    }

    enable() {
        Utils.execAsync(['logind-idle-ctl', 'enable']).catch(console.error);
    }

    disable() {
        Utils.execAsync(['logind-idle-ctl', 'disable']).catch(console.error);
    }
}

export default new IdleInhibitor();
```

## Widget Example

Create `~/.config/ags/widgets/idle-inhibitor.ts`:

```typescript
import idleInhibitor from '../services/idle-inhibitor.ts';

export default () => Widget.Button({
    class_name: 'idle-inhibitor',
    on_clicked: () => idleInhibitor.toggle(),
    child: Widget.Icon({
        icon: idleInhibitor.bind('enabled').as(enabled => 
            enabled ? 'caffeine-on-symbolic' : 'caffeine-off-symbolic'
        ),
    }),
    tooltip_text: idleInhibitor.bind('enabled').as(enabled =>
        enabled ? 'Idle inhibitor active - click to disable' : 'Idle inhibitor inactive - click to enable'
    ),
});
```

## Alternative Widget with Custom Icons

```typescript
export default () => Widget.Button({
    class_name: 'idle-inhibitor',
    on_clicked: () => idleInhibitor.toggle(),
    child: Widget.Label({
        label: idleInhibitor.bind('enabled').as(enabled => 
            enabled ? '󰅶' : '󰾪'  // Nerd font icons
        ),
    }),
    tooltip_text: idleInhibitor.bind('enabled').as(enabled =>
        enabled ? 'Screen will stay awake' : 'Normal idle behavior'
    ),
});
```

## CSS Styling

`~/.config/ags/style.css`:

```css
.idle-inhibitor {
    padding: 0 12px;
    margin: 0 4px;
    border-radius: 8px;
    transition: background-color 200ms;
}

.idle-inhibitor:hover {
    background-color: rgba(255, 255, 255, 0.1);
}

.idle-inhibitor:active {
    background-color: rgba(255, 255, 255, 0.2);
}

/* Optional: different colors based on state */
.idle-inhibitor.active {
    color: #a6e3a1;
}

.idle-inhibitor.inactive {
    color: #585b70;
}
```

## Using in Your Bar

In your main AGS config:

```typescript
import idleInhibitorWidget from './widgets/idle-inhibitor.ts';

const Bar = () => Widget.Window({
    name: 'bar',
    anchor: ['top', 'left', 'right'],
    child: Widget.CenterBox({
        start_widget: Widget.Box({
            children: [
                // ... other widgets
                idleInhibitorWidget(),
            ],
        }),
    }),
});

App.config({
    windows: [Bar()],
});
```

## Advanced: State Indicator

Create a more detailed status indicator:

```typescript
export default () => Widget.Box({
    class_name: 'idle-inhibitor-box',
    children: [
        Widget.Icon({
            icon: idleInhibitor.bind('enabled').as(enabled => 
                enabled ? 'caffeine-on-symbolic' : 'caffeine-off-symbolic'
            ),
        }),
        Widget.Label({
            label: idleInhibitor.bind('enabled').as(enabled =>
                enabled ? 'Active' : 'Inactive'
            ),
        }),
    ],
    on_primary_click: () => idleInhibitor.toggle(),
    on_secondary_click: () => {
        // Right-click menu
        Utils.execAsync(['logind-idle-ctl', 'status']).then(status => {
            print(`Idle inhibitor status: ${status}`);
        });
    },
});
```
