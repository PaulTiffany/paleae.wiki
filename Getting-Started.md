# Getting Started with Paleae

This guide covers the simple steps to download and run Paleae on your system. Because it's a single, dependency-free Python script, no installation is required.

## Visual Quickstart

```mermaid
graph LR
    A["<b>Start</b><br>Project Dir"] --> B["<b>Step 1</b><br>Download Script"];
    B --> C["<b>Step 2</b><br>Run Paleae"];
    C --> D["<b>Step 3</b><br>Get Snapshot"];

    subgraph Legend
        direction LR
        L1(Script: `paleae.py`)
        L2(Command: `python3 paleae.py`)
        L3(Output: `repo_snapshot.json`)
    end

    style L1 fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style L2 fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style L3 fill:#fff,stroke:#333,stroke-dasharray: 5 5
```

---

## 1. Download the Script

You can download `paleae.py` directly from your terminal.

### macOS / Linux
```bash
curl -fsSL https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -o paleae.py
```

### Windows (PowerShell)
```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -OutFile paleae.py
```

## 2. Run Paleae

Navigate your terminal to the root directory of the project you want to snapshot, then execute the script.

```bash
# It's recommended to use python3 to ensure a modern version
python3 paleae.py
```

## 3. Check the Output

By default, Paleae will create a file named `repo_snapshot.json` in the directory where you ran the command. This single file contains the complete snapshot of all discovered text files in your project.

Congratulations, you've created your first snapshot!

---

## What's Next?

- **[Usage Guide](Usage-Guide)**: Learn about all the available command-line options.
- **[Configuration](Configuration)**: Discover how to use a `.paleaeignore` file to control which files are included.
- **[Advanced Usage](Advanced-Usage)**: See how to use profiles and other features for specialized workflows.

## Getting Help

- Run `python paleae.py --help` for command-line options.
- Check the [Troubleshooting](Troubleshooting) guide for common issues.

---
[Home](Home) | [Usage Guide](Usage-Guide) | [Configuration](Configuration) | [API Reference](API-Reference)