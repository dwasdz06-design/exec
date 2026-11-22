# Synapse

A high-performance, lightweight execution environment featuring the classic Synapse UI, embedded Monaco code editor, and an automated bootstrapper/updater system.

---

## Features

- **Iconic Synapse UI**: Dark-themed, responsive WPF interface optimized for low resource consumption.
- **Monaco Code Editor**: Full-featured code editor (powered by Chromium Embedded Framework) with syntax highlighting, auto-completion, and multi-tab script management.
- **Automated Bootstrapper**: Built-in verification and update system ensuring all core components and dependencies remain up to date.
- **Clean Architecture**: Core binaries and CEF dependencies isolated within the `bin/` directory for a clutter-free root folder.
- **Multi-Instance Support**: Built-in support for multiple concurrent client environments.

---

## Directory Structure

```text
Synapse/
├── SynapseUI.exe          # Main application launcher
├── OctaneBypass.dll       # Core bridge module
├── SynapseUI.exe.config   # .NET runtime configuration
├── bin/                   # Runtime dependencies (CefSharp, Chromium, libraries)
│   ├── custom/            # Monaco editor web assets & syntax definitions
│   ├── locales/           # Localization packages
│   └── swiftshader/       # Software rendering fallback
├── scripts/               # Custom user scripts (.lua, .txt)
└── workspace/             # File outputs, logs, and persistent script storage
```

---

## System Requirements

- **Operating System**: Windows 10 / Windows 11 (64-bit recommended)
- **Runtime**: [.NET Framework 4.7.2](https://dotnet.microsoft.com/download/dotnet-framework/net472) or higher
- **Visual C++ Redistributable**: Visual C++ 2015–2022 Redistributable (x86)
- **DirectX**: DirectX 9.0c or higher (for hardware-accelerated editor rendering)


---

## Troubleshooting

### Antivirus False Positives
Because the binaries are protected with code obfuscation and packing techniques to protect intellectual property, certain antivirus engines may flag the executables as generic suspicious files (`Generic.Malware`, `Heur.Trojan`).
- **Solution**: Add the application installation folder to your antivirus / Windows Defender Exclusions list.

---

## Disclaimer

This software is distributed strictly for educational, testing, and reverse-engineering research purposes. All trademarks, logos, and brand names are the property of their respective owners.
