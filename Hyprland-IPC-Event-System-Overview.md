# Event System Overview

The SuperWallpaper event system enables reactive wallpapers that respond to external system changes. This document explains the core concepts and event flow.

## Core Components

### Event Types (ISystemEvent)
Data classes that carry information about what happened:
- Inherit from `EventArgs` for .NET compatibility
- Contain relevant data (workspace ID, window info, etc.)
- Examples: `WorkspaceV2Event`, `HyprlockStateEvent`

All Hyprland IPC events can be found [HERE](https://wiki.hypr.land/IPC/)

### Event Subscribers
Your wallpaper objects that react to events:
- Subscribe to specific event types in `_Ready()`
- Implement handler methods that receive event data
- Update visuals, animations, or behavior based on events

## Event Flow

```
External System → Provider   →   EventManager → Your Objects
     ↓               ↓                ↓             ↓
┌─────────────┐ ┌─────────────┐ ┌───────────┐ ┌─────────────┐
│  Hyprland   │ │ Hyprland    │ │ Event     │ │ Mesh        │
│ IPC Socket  │→│ Event       │→│ Manager   │→│ Instance3D  │
│             │ │ Provider    │ │           │ │             │
└─────────────┘ └─────────────┘ └───────────┘ └─────────────┘
                                     ↑
┌─────────────┐ ┌─────────────┐      │        ┌─────────────┐
│ ~/.cache/   │ │ Hyprlock    │      │        │ Your Custom │
│ hyprlock_   │→│ Wrapper     │──────┘        │ Objects     │
│ state       │ │ Provider    │               │             │
└─────────────┘ └─────────────┘               └─────────────┘
```

## Initialization Sequence

### 1. EventManager Construction
```csharp
private EventManager()
{
    RegisterProviders([
        new HyprlandEventProvider(),
        // Optional
        // To use it you need to start Hyprlock with Wrapper Script Providers/ExampleCustomProviders/hyprlock-wrapper.sh
        new HyprlockWrapperProvider()  // Optional, 
    ]);
}
```

### 2. Object Subscription
Scene objects subscribe to events they care about:
```csharp
public override void _Ready()
{
    EventManager.Instance.Subscribe<WorkspaceV2Event>(OnWorkspaceChanged);
    EventManager.Instance.Subscribe<HyprlockStateEvent>(OnLockStateChanged);
}
```

## Provider Details

### HyprlandEventProvider
- **Connection**: Unix domain socket (`$XDG_RUNTIME_DIR/hypr/$HYPRLAND_INSTANCE_SIGNATURE/.socket2.sock`)
- **Protocol**: Reads line-based IPC messages from Hyprland
- **Format**: `EVENTNAME>>arg1,arg2,arg3`
- **Mapping**: Uses reflection to find event classes with `[HyprlandEvent]` attributes
- **Parsing**: Automatically converts string arguments to appropriate C# types

### HyprlockWrapperProvider  
- **Monitoring**: FileSystemWatcher on `~/.cache/hyprlock_state`
- **Content**: Reads "locked" or "unlocked" from file
- **Debouncing**: 50ms delay to prevent multiple rapid events
- **Error Handling**: Automatic restart on watcher failures

## Event Dispatch Mechanism

### Type-Safe Subscription
```csharp
public void Subscribe<TEvent>(Action<TEvent> handler) where TEvent : ISystemEvent
{
    var type = typeof(TEvent);
    if (!_handlers.ContainsKey(type))
        _handlers[type] = [];
    _handlers[type].Add(handler);
}
```

### Dynamic Invocation
```csharp
private void Dispatch(ISystemEvent evt)
{
    var type = evt.GetType();
    if (!_handlers.TryGetValue(type, out var list)) return;
    
    foreach (var del in list)
        del.DynamicInvoke(evt);
}
```

## Threading Model

- **Providers**: Run on background threads (non-blocking)
- **Event Handlers**: Executed on main thread (safe for Godot operations)
- **Synchronization**: EventManager handles thread-safe event dispatch
- **File Watching**: Uses .NET FileSystemWatcher with async callbacks

## Memory Management

### Subscription Cleanup
Always unsubscribe in `_ExitTree()` to prevent memory leaks:
```csharp
public override void _ExitTree()
{
    EventManager.Instance.Unsubscribe<WorkspaceV2Event>(OnWorkspaceChanged);
    EventManager.Instance.Unsubscribe<HyprlockStateEvent>(OnLockStateChanged);
}
```

### Provider Lifecycle
```csharp
// Starts all registered providers
EventManager.Instance.StartAll();

// Stops all providers (cleanup on exit)
EventManager.Instance.StopAll();
```

## Performance Characteristics

- **Event Filtering**: Only events with registered handlers are processed
- **Lazy Loading**: Event types discovered via reflection at startup
- **Minimal Overhead**: Direct method invocation after type resolution
- **Debouncing**: Rapid identical events are collapsed into single notifications

## Error Handling

### Provider Resilience
- Socket disconnections trigger automatic reconnection attempts
- File watcher errors restart the monitoring automatically
- Invalid event data is logged but doesn't crash the system

### Graceful Degradation
- Missing event handlers are silently ignored
- Malformed event data falls back to default values
- Provider failures don't affect other providers