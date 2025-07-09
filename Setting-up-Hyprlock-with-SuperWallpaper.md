# Setting up Hyprlock with SuperWallpaper

This guide shows how to configure Hyprlock to work with the SuperWallpaper event system using the included wrapper script.

## Overview

The SuperWallpaper template includes `HyprlockWrapperProvider` that monitors lock/unlock events by watching a state file. The `hyprlock-wrapper.sh` script acts as a bridge between Hyprlock and your wallpaper.

## How It Works

```
Hyprlock → hyprlock-wrapper.sh → ~/.cache/hyprlock_state → HyprlockWrapperProvider → Your Wallpaper
    ↓              ↓                      ↓                        ↓                    ↓
Outputs logs   Parses logs        Writes "locked"/"unlocked"   Watches file      Animates objects
```

## Setup Steps

### 1. Locate the Wrapper Script

The wrapper script is included in your project:
```
Scripts/Events/Providers/ExampleCustomProviders/hyprlock-wrapper.sh
```

### 2. Make the Script Executable

```bash
chmod +x /path/to/your/project/Scripts/Events/Providers/ExampleCustomProviders/hyprlock-wrapper.sh
```

### 3. Configure Hyprland Keybind

Edit your `~/.config/hypr/hyprland.conf` to use the wrapper instead of direct hyprlock:

```conf
# Replace direct hyprlock binding
# bind = Super, L, exec, hyprlock

# Use the wrapper script instead
bind = Super, L, exec, /home/yourusername/your-project/Scripts/Events/Providers/ExampleCustomProviders/hyprlock-wrapper.sh
```

**Example (update paths to match your setup):**
```conf
bind = Super, L, exec, /home/kotoxik/hyprland-super-wallpaper-template/Scripts/Events/Providers/ExampleCustomProviders/hyprlock-wrapper.sh
```

### 4. Configure Hypridle

Edit your `~/.config/hypr/hypridle.conf` to also use the wrapper:

```conf
listener {
    timeout    = 60
    on-timeout = /home/yourusername/your-project/Scripts/Events/Providers/ExampleCustomProviders/hyprlock-wrapper.sh
}

# You can also set up additional timeouts
listener {
    timeout    = 300
    on-timeout = /home/yourusername/your-project/Scripts/Events/Providers/ExampleCustomProviders/hyprlock-wrapper.sh
}
```

**Example:**
```conf
listener {
    timeout    = 60
    on-timeout = $HOME/hyprland-super-wallpaper-template/Scripts/Events/Providers/ExampleCustomProviders/hyprlock-wrapper.sh
}
```

## Wrapper Script Behavior

### State File Location
The script writes lock state to:
```
~/.cache/hyprlock_state
```

### State Values
- `locked` - Screen is locked (Hyprlock is active)
- `unlocked` - Screen is unlocked (user authenticated)

### Log Parsing
The wrapper monitors Hyprlock's output for this specific line:
```
[LOG] auth: authenticated for hyprlock
```

When detected, it writes `unlocked` to the state file.

## Verifying Setup

### 1. Test Manual Lock
```bash
# Lock the screen manually
Super + L
```

### 2. Check State File
```bash
# Should show "locked" when locked, "unlocked" when unlocked
cat ~/.cache/hyprlock_state
```

### 3. Monitor Wallpaper Response
Your wallpaper should animate when locking/unlocking (if using the default `MeshInstance3d.cs`).

### 4. Check Logs
The wrapper script logs to stderr, visible in terminal:
```bash
# Run manually to see logs
/path/to/hyprlock-wrapper.sh
```

## Troubleshooting

### Wrapper Script Not Working

**Check file permissions:**
```bash
ls -la /path/to/hyprlock-wrapper.sh
# Should show: -rwxr-xr-x (executable)
```

**Test the script manually:**
```bash
# Run in terminal to see output
/path/to/your/project/Scripts/Events/Providers/ExampleCustomProviders/hyprlock-wrapper.sh
```

### State File Issues

**Check if state file exists:**
```bash
ls -la ~/.cache/hyprlock_state
```

**Manually test file watching (In Godot):**
```bash
# In one terminal, watch the file
watch -n 0.1 cat ~/.cache/hyprlock_state

# In another terminal, manually change it
echo "locked" > ~/.cache/hyprlock_state
echo "unlocked" > ~/.cache/hyprlock_state
```

### Hyprland Configuration

**Verify keybind is updated:**
```bash
# Check your hyprland config
grep -n "hyprlock" ~/.config/hypr/hyprland.conf
```

**Reload Hyprland config:**
```bash
hyprctl reload
```

### Hypridle Configuration

**Check if hypridle is running:**
```bash
pgrep hypridle
```

**Restart hypridle:**
```bash
pkill hypridle
hypridle &
```

### Provider Not Responding

**Check if HyprlockWrapperProvider is enabled in EventManager:**
```csharp
// In EventManager.cs, ensure this line is uncommented:
new HyprlockWrapperProvider()
```

**Verify your wallpaper subscribes to the event:**
```csharp
public override void _Ready()
{
    EventManager.Instance.Subscribe<HyprlockStateEvent>(OnLockStateChanged);
}

private void OnLockStateChanged(HyprlockStateEvent args)
{
    GD.Print($"Lock state changed: {(args.Locked ? "LOCKED" : "UNLOCKED")}");
    // Your code here
}
```

## Alternative: Using Direct Path

If you prefer not to modify configs every time you move the project:

### 1. Create a Symlink
```bash
ln -s /path/to/your/project/Scripts/Events/Providers/ExampleCustomProviders/hyprlock-wrapper.sh ~/.local/bin/hyprlock-wrapper
```

### 2. Use Symlink in Configs
```conf
# hyprland.conf
bind = Super, L, exec, hyprlock-wrapper

# hypridle.conf
listener {
    timeout    = 60
    on-timeout = hyprlock-wrapper
}
```

## 

You can modify `hyprlock-wrapper.sh` to:
- Change the state file location
- Add additional log parsing
- Integrate with other lock screen software
- Add custom notifications