# Features

## 🚀 Performance Optimizations
- **Compile Throttling**  
  Limits chunk section rebuilds per tick to stabilize frame pacing.

- **Flag‑based Geometry Detection**  
  Detects block changes via flags instead of expensive hash scans.

- **Smart Skipping**  
  Skips empty and light‑only rebuilds to save CPU cycles.

## 📊 HUD Overlay
- Toggleable in config.
- Displays live stats: rebuilds per tick, skipped sections, and compile time.

## 🔄 Compatibility
- Works seamlessly with **Sodium** and **Iris**.
- Client‑side only → safe to use on any server.