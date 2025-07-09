# SuperWallpaper Wiki

SuperWallpaper is a Godot‐based dynamic wallpaper framework for Hyprland that reacts to system events—workspace changes, window events, screen lock/unlock—and can be extended with your own data sources.

---

## 1. Getting Started

- **📖 [[Using the Template]]**  
  Clone and configure the SuperWallpaper template. Covers prerequisites, installation steps, and basic customization.

- **🏗️ [[Project Structure]]**  
  Explore the codebase layout and learn how components interact.

---

## 2. Core Concepts

- **⚡ [[Hyprland IPC Event System Overview]]**  
  Deep dive into the EventManager architecture: providers, subscribers, and the event lifecycle from Hyprland to your wallpaper objects.

- **🔧 [[Custom Events and Providers]]**  
  Extend SuperWallpaper with your own events—battery levels, weather data, or any external source—using built-in examples as a guide.

---

## 3. Configuration

- **🔒 [[Setting up Hyprlock with SuperWallpaper]]**  
  Integrate Hyprlock for lock/unlock animations via the included wrapper script.
- **🏁 [[Hyprland Configuration for SuperWallpaper]]**  
  Configure Hyprland to work with SuperWallpaper.

---

## 4. Key Features

- **Event-Driven Architecture**: React in real time to workspace switches, window events, and custom system signals  
- **Hyprland Integration**: Direct IPC connection for low-latency updates  
- **Lock Screen Animations**: Seamlessly respond to Hyprlock state changes  
- **Extensible Design**: Add new event providers with minimal boilerplate  
- **Performance Optimized**: Background threading and efficient event dispatch

---

## 5. Example Workflows

- **Workspace Transitions**: Animate objects when you switch workspaces  
- **Window Events**: Trigger visual effects on application open/close  
- **System Monitoring**: Display battery, weather, or system-load information  
- **Time-Based Themes**: Evolve your wallpaper automatically throughout the day  
- **Lock Screen Transitions**: Custom animations on lock/unlock  

---

## 6. Troubleshooting

1. Check **[[Project Structure]]** to confirm file organization  
2. Review **[[Hyprland IPC Event System Overview]]** for IPC setup  
3. Verify Hyprlock integration via **[[Setting up Hyprlock with SuperWallpaper]]**  
4. Consult **[[Custom Events and Providers]]** for extending functionality  

---

## 7. Contributing

SuperWallpaper thrives on community input!  
- Add new event sources: see **[[Custom Events and Providers]]**  
- Understand module interactions: see **[[Project Structure]]**  
- File issues or pull requests on GitHub—every contribution helps.

Happy wallpaper crafting! 🎨
