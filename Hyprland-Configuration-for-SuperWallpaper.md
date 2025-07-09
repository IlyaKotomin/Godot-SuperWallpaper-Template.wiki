# Hyprland Configuration for SuperWallpaper

This guide explains how to configure Hyprland to properly display your SuperWallpaper as a desktop wallpaper using the hyprwinwrap plugin.

## Overview

SuperWallpaper requires the `hyprwinwrap` plugin to function as a true wallpaper that sits behind your desktop windows. Without this plugin, your wallpaper will appear as a regular window instead of being integrated into the desktop.

## Prerequisites

- Hyprland window manager
- hyprwinwrap plugin for Hyprland
- SuperWallpaper project compiled and ready to run

## Installation Steps

### 1. Install hyprwinwrap Plugin

Install hyprwinwrap plugin, you can find instructions [HERE](https://github.com/hyprwm/hyprland-plugins)

### 2. Configure Hyprland

Edit your `~/.config/hypr/hyprland.conf` to load and configure the plugin:

```conf
# Load the hyprwinwrap plugin
plugin {
    # Load other plugins first if you have any
    # hyprbars
    # hyprexpo
    
    # Configure hyprwinwrap for SuperWallpaper
    hyprwinwrap {
        # This should match your project's namespace/window class
        class = hyprland-super-wallpaper-template
    }
}
```

### 3. Customize for Your Project

If you've changed your project namespace or want to use a different class name:

#### Match Your Project Namespace
Update the `class` value to match your project's namespace:

```conf
plugin {
    hyprwinwrap {
        class = YourCustomNamespace  # Change this to your project's namespace
    }
}
```

#### Add Autostart Configuration (if needed)
```bash
exec-once = /path/to/your/hyprland-super-wallpaper-template\your_build_file.sh &
```

## Running Your Wallpaper

### 1. Start Your SuperWallpaper
Navigate to your project directory and run your compiled wallpaper:

```bash
cd /path/to/your/hyprland-super-wallpaper-template
./your_build_name.sh  # godot provides you build file and .sh script to run it
```

### 2. Verify Wallpaper Integration
Your wallpaper should now appear behind all windows. You can verify this by:

- Opening applications - they should appear over your wallpaper
- Switching workspaces - wallpaper should react to workspace changes
- Moving windows - wallpaper should remain in the background

## Troubleshooting

### Wallpaper Appears as Regular Window

**Cause**: hyprwinwrap plugin not loaded or class name mismatch

**Solutions**:
1. Verify plugin is loaded:
   ```bash
   hyprctl plugin list
   ```

2. Check class name matches:
   ```bash
   hyprctl clients | grep -i "class"
   ```

3. Ensure your class name in hyprland.conf matches your application

### Plugin Won't Load

**Cause**: Plugin compilation issues or missing dependencies

**Solutions**:
1. Check Hyprland version compatibility
2. Rebuild plugin for your Hyprland version
3. Check plugin path in configuration

### Wallpaper Not Responding to Events

**Cause**: Event system not properly initialized or Hyprland socket issues

**Solutions**:
1. Verify Hyprland environment variables:
   ```bash
   echo $HYPRLAND_INSTANCE_SIGNATURE
   echo $XDG_RUNTIME_DIR
   ```

2. Check EventManager startup in your `Main.cs`:
   ```csharp
   public override void _Ready() => EventManager.Instance.StartAll();
   ```

3. Monitor console output for event system errors

## Complete Example Configuration

Here's a complete example of the relevant sections in `hyprland.conf`:

```conf
# Plugin configuration
plugin {
    hyprwinwrap {
        class = hyprland-super-wallpaper-template
    }
}
```
## Notes

- The hyprwinwrap plugin is essential for proper wallpaper functionality
- Class names are case-sensitive and must match exactly
- Your wallpaper should start automatically when Hyprland loads (you may want to add it to your startup scripts)

Happy wallpapering! 🌊