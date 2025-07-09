# Project Structure

This document explains the SuperWallpaper codebase organization and how different components work together.

## Root Files

- `Main.cs` - Entry point that starts the EventManager when the scene loads
- `Main.tscn` - Main Godot scene containing your wallpaper objects
- `MeshInstance3d.cs` - Example animated object that responds to events
- `project.godot` - Godot project configuration

## Core Architecture

### Scripts/Events/
The event system is the heart of SuperWallpaper, enabling reactive wallpaper behavior.

#### EventManager.cs
Central singleton that manages all event subscriptions and providers:
- **StartAll()** - Initializes all registered event providers
- **Subscribe\<T\>()** - Register event handlers for specific event types
- **Unsubscribe\<T\>()** - Remove event handlers
- **RegisterProvider()** - Add custom event sources

#### Providers/
Event sources that listen to external systems and emit events:

**HyprlandEventProvider.cs**
- Connects to Hyprland's Unix socket (`$XDG_RUNTIME_DIR/hypr/$HYPRLAND_INSTANCE_SIGNATURE/.socket2.sock`)
- Parses Hyprland IPC events and converts them to C# events
- Uses reflection to automatically map event names to classes

**ExampleCustomProviders/HyprlockWrapperProvider.cs**
- Monitors `~/.cache/hyprlock_state` file for lock/unlock state
- Uses FileSystemWatcher for real-time file changes
- Dispatches HyprlockStateEvent when state changes

#### EventTypes/
Event data classes that carry information from providers to subscribers:

**Built-in Hyprland Events** (automatically generated from IPC):
- `WorkspaceV2Event` - Workspace changes
- `ActiveWindowV2Event` - Active window changes
- `OpenWindowEvent` - New windows
- `CloseWindowEvent` - Closed windows
- And many more...

**ExampleCustomEvents/HyprlockStateEvent.cs**
- Custom event for lock/unlock state
- Contains boolean `Locked` property

#### Contracts/
Interfaces and attributes that define the event system structure:

**Interfaces/ISystemEvent.cs**
- Base interface all events must implement
- Extends EventArgs for .NET compatibility

**Interfaces/IEventProvider.cs**
- Interface for event sources
- Defines Start(), Stop(), and OnEvent methods

**Attributes/HyprlandEventAttribute.cs**
- Attribute to mark classes as Hyprland events
- Maps event names to C# classes

## Event Flow

```
External System → Provider → EventManager → Subscribers
     ↓               ↓           ↓             ↓
  Hyprland     HyprlandEvent   StartAll()   Your Godot Objects
  Hyprlock     WrapperProvider Subscribe()
```

## Example Usage Patterns

### 1. Scene Objects (MeshInstance3d.cs)
```csharp
public override void _Ready()
{
    EventManager.Instance.Subscribe<WorkspaceV2Event>(OnWorkspaceChanged);
    EventManager.Instance.Subscribe<HyprlockStateEvent>(OnLockStateChanged);
}

private void OnWorkspaceChanged(WorkspaceV2Event args)
{
    // React to workspace changes
    var workspaceId = args.WorkspaceId;
}
```

### 2. Entry Point (Main.cs)
```csharp
public override void _Ready() => EventManager.Instance.StartAll();
```

## Adding New Components

### Custom Event Provider
1. Implement `IEventProvider` interface
2. Register in EventManager constructor
3. Emit events using `OnEvent?.Invoke(this, eventObject)`

### Custom Event Type
1. Create class inheriting from `EventArgs` and `ISystemEvent`
3. Call it from your provider
2. Subscribe to it in your scene objects

### New Scene Objects
1. Create C# script inheriting from appropriate Godot node
2. Subscribe to events in `_Ready()`
3. Implement event handlers
4. Add to scene and assign script

## Performance Considerations

- **Event Providers** run in background threads
- **Event Handlers** execute on main thread, keep them lightweight
- **Debouncing** prevents excessive event firing
- **Cleanup** unsubscribe in `_ExitTree()` to prevent memory leaks

## File Dependencies

```
Main.cs
├── EventManager.cs
    ├── HyprlandEventProvider.cs
    │   └── WorkspaceV2Event.cs (+ other Hyprland events)
    ├── HyprlockWrapperProvider.cs
    │   └── HyprlockStateEvent.cs
    └── IEventProvider.cs
        └── ISystemEvent.cs

MeshInstance3d.cs
├── EventManager.cs (Subscribe/Unsubscribe)
├── WorkspaceV2Event.cs
└── HyprlockStateEvent.cs
```
