# WSL Keep Alive

> WSL distro auto-start on Windows boot. No terminal window required. No admin privileges needed.

## Problem

WSL 2 automatically terminates a distribution when the last process exits (~8 seconds after closing the last terminal). This means services like Docker, systemd user units, or AI agents running inside WSL die when you close Windows Terminal.

The common workaround — keeping a Terminal window open forever — is fragile and annoying.

## Solution

**Three-layer keep-alive + one boot trigger:**

```
┌─ Windows layer:   vmIdleTimeout=0
│   Prevents WSL 2 VM from deallocating when idle
│
├─ Distro layer:    systemd=true
│   systemd runs as PID 1, never exits
│
├─ User layer:      linger=yes + your background services
│   User-level systemd services survive logouts
│
└─ Boot trigger:    Startup folder VBS script
    Taps WSL once at logon — then everything stays alive
```

## Quick Setup

### 1. WSL global config (Windows side)

Create or edit `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
vmIdleTimeout=0
```

### 2. Distro config (inside WSL)

Edit `/etc/wsl.conf`:

```ini
[boot]
systemd=true
```

### 3. Enable linger (inside WSL)

```bash
loginctl enable-linger $USER
```

### 4. Boot trigger

Save this as a `.vbs` file in your Windows Startup folder:

**Location** (paste in File Explorer address bar): `shell:startup`

**Filename**: `wsl-auto-start.vbs`

```vbscript
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "wsl --distribution Ubuntu-24.04", 0, False
```

> Replace `Ubuntu-24.04` with your distro name (`wsl -l -v` to check).

That's it. Reboot and WSL will be alive in the background.

## How it works

| Component | Role |
|-----------|------|
| `vmIdleTimeout=0` | Keeps the WSL 2 lightweight VM from powering down |
| `systemd=true` | systemd runs as PID 1 inside the distro — always alive |
| `linger=yes` | User systemd services start at boot and survive logout |
| Startup VBS | Fires once at logon, hidden window, touches WSL to wake it |

Once the distro is touched, systemd + linger keep it running indefinitely. Closing all terminal windows does nothing — the distro stays up.

## Verify

```bash
# Check WSL uptime
uptime -s

# Check your background service
systemctl --user is-active your-service-name
```

## Uninstall

Delete the VBS file from the Startup folder:

```bash
# From WSL:
rm "/mnt/c/Users/$USER/AppData/Roaming/Microsoft/Windows/Start Menu/Programs/Startup/wsl-auto-start.vbs"
```

Or open `shell:startup` in File Explorer and delete it.

No registry changes. No scheduled tasks. No admin rights. Just one file.

## Requirements

- Windows 10/11 with WSL 2
- systemd support in your distro (Ubuntu 22.04+, Debian 12+, etc.)

## License

MIT
