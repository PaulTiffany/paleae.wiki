# Getting Started with Paleae

This guide covers the simple steps to download and run Paleae on your system. Because it's a single, dependency-free Python script, no installation is required.

## Visual Quickstart

```mermaid
graph TD
    A["<b>Start</b><br>You have a project directory with code."];
    B["<b>Step 1: Download</b><br>Run `curl` or `Invoke-WebRequest` to get the script."];
    C["<b>Step 2: Run</b><br>Execute `python3 paleae.py` in your project directory."];
    D["<b>Step 3: Get Output</b><br>Paleae creates a `repo_snapshot.json` file."];
    E["<b>Done</b><br>Use the snapshot for AI analysis, reporting, or archival."];

    A --> B;
    B --> C;
    C --> D;
    D --> E;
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

- **[Usage Guide](Usage-Guide.md)**: Learn about all the available command-line options.
- **[Configuration](Configuration.md)**: Discover how to use a `.paleaeignore` file to control which files are included.
- **[Advanced Usage](Advanced-Usage.md)**: See how to use profiles and other features for specialized workflows.

## Getting Help

- Run `python paleae.py --help` for command-line options.
- Check the [Troubleshooting](Troubleshooting.md) guide for common issues.

---
[Home](Home.md) | [Usage Guide](Usage-Guide.md) | [Configuration](Configuration.md) | [API Reference](API-Reference.md)