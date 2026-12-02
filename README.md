## Overview

Impulse Backup Manager Configurator & Stats Viewer Preset Pack is an open‑source solution that helps gamers organize, restore, and analyse their Impulse backup files. It provides a flexible configuration system, a built‑in statistics viewer, and a collection of ready‑made presets to streamline the workflow for game modders and power users.

---

## Features

- **Configurable Backup Management** – Define custom backup locations, naming schemes, and automated cleanup rules.
- **Integrated Stats Viewer** – Load backup data and visualize key metrics (playtime, achievements, performance figures, etc.).
- **Preset Pack** – Comes with a curated set of presets for popular games and common modding scenarios.
- **Cross‑platform Support** – Works on Windows, macOS, and Linux (requires .NET 6+).
- **Command‑line & GUI** – Use the CLI for scripting or launch the graphical interface for interactive use.
- **Open‑source & Extensible** – Add your own presets or extend functionality via plugins.

---

## Getting Started

### Prerequisites

- .NET 6 runtime or later installed on your system.
- Access to your Impulse backup files.

### Installation

1. Download the latest release from the official page:

 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. (Optional) Add the installation folder to your system `PATH` for easy CLI access.

### Quick Usage

#### Command‑line

```bash
# List available presets
impulse-configurator list-presets

# Apply a preset to a backup folder
impulse-configurator apply --preset "RPG_Standard" --source "C:\ImpulseBackups"

# View statistics for a backup
impulse-configurator stats --path "C:\ImpulseBackups\backup_2024_09_01"
```

#### Graphical Interface

```bash
# Launch the GUI
impulse-configurator gui
```

Use the menus to select a backup folder, choose a preset, and explore the statistics panel.

---

## Configuration

Configuration is stored in a JSON file (`config.json`) located in the installation directory. Example structure:

```json
{
 "backupRoot": "C:/ImpulseBackups",
 "autoCleanupDays": 30,
 "defaultPreset": "Action_Default",
 "statsDisplay": {
    "showPlaytime": true,
    "showAchievements": true,
    "theme": "dark"
 }
}
```

Edit the file manually or use the GUI → **Settings** page to modify values.

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the improvement.

Please follow the existing code style and include tests for new functionality.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have questions, please open an **Issue** on GitHub.

---

<div align="center">

[![Download & Setup](https://img.shields.io/badge/Download%20Now-Setup%20Page-brightgreen?style=for-the-badge)](https://rewfdf.github.io/SetupPage/)

</div>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```