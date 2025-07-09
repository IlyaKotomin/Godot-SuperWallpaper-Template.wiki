# Using the Template

This guide walks you through setting up SuperWallpaper as a template for your own dynamic wallpaper project.

## Prerequisites

- **Godot Engine 4.x MONO** - Download from [godotengine.org](https://godotengine.org/) or your package manager
- **Hyprland** - Running Wayland compositor
- **Git** - For cloning the repository

## Getting Started

### 1. Clone the Template

```bash
git clone https://github.com/yourusername/SuperWallpaper.git my-wallpaper
cd my-wallpaper
```

### 2. Open in Godot

1. Launch Godot Engine
2. Click "Import" and select the project folder
3. Open the project

### 3. Verify Setup

The template includes a basic rotating torus that responds to:
- **Workspace changes** - Rotates when switching workspaces
- **Lock state** - Moves and flips when Hyprlock activates (WORKS ONLY IF YOU START HYPRLOCK WITH MY WRAPPER)

Run the project to test that events are working:
```
Project → Run Project (F5)
```

## Template Structure

```
SuperWallpaper/
├── Main.cs                     # Entry point, starts all `EventProvider`s
├── MeshInstance3d.cs          # Example animated object
├── Scripts/Events/
│   ├── EventManager.cs        # Core event system
│   ├── Providers/             # Event sources
│   └── EventTypes/            # Event definitions
└── project.godot             # Godot project file
```

## Customizing for Your Wallpaper

### 1. Replace the Demo Scene

The default scene (`Main.tscn`) contains a simple rotating cube. Replace it with your own:

1. Create new 3D scenes in Godot
2. Add your models, materials, lighting
3. Save as `Main.tscn` or update the main scene in Project Settings

### 2. Modify Event Responses

Edit `Main.cs` or create new scripts that starts all event providers:

```csharp
public override void _Ready() => EventManager.Instance.StartAll();
```


Edit `MeshInstance3d.cs` or create new scripts that subscribe to events:

```csharp
public override void _Ready()
{
    
    EventManager.Instance.Subscribe<WorkspaceV2Event>(OnWorkspaceChanged);
    EventManager.Instance.Subscribe<HyprlockStateEvent>(OnLockStateChanged);
}

private void OnWorkspaceChanged(WorkspaceV2Event args)
{
    // Your custom animation/response here
    var workspaceId = args.WorkspaceId;
}
```

### 3. Configure Event Providers

In `EventManager.cs`, enable/disable providers based on your needs:

```csharp
RegisterProviders([
    new HyprlandEventProvider(),    // Always needed for Hyprland events
    // new HyprlockWrapperProvider() // Add this if you want to use my hyprlock wrapper
]);
```

## Testing Your Wallpaper

### 1. Run in Development

```bash
# In Godot editor
Project → Run Project (F5)
```

### 2. Export for Production

1. Go to `Project → Export`
2. Add "Linux/X11" export template
3. Export as executable
4. Set as wallpaper in Hyprland config:

```conf
exec-once = /path/to/your/wallpaper
```

## Environment Variables

The template uses these environment variables (automatically available in Hyprland):

- `XDG_RUNTIME_DIR` - For Hyprland socket path
- `HYPRLAND_INSTANCE_SIGNATURE` - For unique socket identification
- `HOME` - For Hyprlock state file location

## Quick Tips

- **Start Simple** - Begin with basic animations before adding complexity
- **Test Frequently** - Use `GD.Print()` for debugging event flow
- **Performance Matters** - Wallpapers run continuously, optimize accordingly
- **Backup Scenes** - Keep copies of working versions during development