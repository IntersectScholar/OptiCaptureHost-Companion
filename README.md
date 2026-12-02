# OptiCaptureHost‑Companion

**Author:** IntersectScholar

**Domain:** Gaming utilities – session management & overlay enhancements

---

## Overview

OptiCaptureHost‑Companion is an open‑source companion application designed to help gamers manage and enhance their OptiCaptureHost sessions. It provides an intuitive overlay, automated session handling, and performance‑tuning options, making it easier to capture, replay, and analyze gameplay moments.

---

## Key Features

- **Session Management** – Start, pause, and stop captures directly from an in‑game overlay.
- **Overlay Display** – Real‑time information panel showing capture status, frame rate, and resource usage.
- **Automation Scripts** – Customizable scripts to trigger captures based on game events or hotkeys.
- **Performance Toolkit** – Options to limit CPU/GPU impact, adjust frame buffers, and log performance metrics.
- **Cross‑Game Compatibility** – Works with a wide range of DirectX/OpenGL/Vulkan titles.
- **Open‑Source & Extensible** – Fully documented codebase for community contributions and plugin development.

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Run the installer and follow the on‑screen prompts.

3. After installation, launch **OptiCaptureHost‑Companion** and configure your preferred settings (see below).

---

### Quick Start

| Action | Shortcut | Description |
|--------|----------|-------------|
| Start Capture | **F9** | Begins a new recording session. |
| Pause Capture | **F10** | Temporarily halts the current session. |
| Stop Capture | **F11** | Ends the session and saves the file. |
| Toggle Overlay | **Ctrl + O** | Shows or hides the on‑screen panel. |

### Configuration File

The companion reads `config.yaml` located in the installation directory. Example snippet:

```yaml
overlay:
 enabled: true
 opacity: 0.85
 position: top-right

performance:
 max_cpu_usage: 30 # percent
 max_gpu_usage: 25 # percent
 frame_skip: 0

scripts:
 on_start: scripts/start_hook.lua
 on_stop: scripts/stop_hook.lua
```

- Edit the file with any text editor.
- Changes are applied automatically after saving; no restart required.

### Advanced Automation

Create Lua scripts in the `scripts/` folder and reference them in `config.yaml`. Example to auto‑capture when player health drops below 20 %:

```lua
function onHealthChange(health)
    if health < 20 then
        host:startCapture()
    end
end
```

---

## Contributing

Contributions are welcome! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Submit a pull request with a clear description of changes.

Read the [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines and coding standards.

---

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## Support

If you encounter any issues or have questions, open an issue on GitHub or join the discussion in the project’s **Discussions** tab.

---

### Get Started

<a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Get%20Started-Now-green?style=for-the-badge" alt="Get Started"></a>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```