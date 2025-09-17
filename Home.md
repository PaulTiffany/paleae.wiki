# Paleae Wiki

Welcome to the Paleae documentation wiki! Paleae is a single-file, zero-dependency tool that creates structured JSON/JSONL snapshots of your codebase optimized for AI analysis.

## Quick Navigation

- **[[Getting Started](https://github.com/PaulTiffany/paleae/wiki/Getting-Started)](https://github.com/PaulTiffany/paleae/wiki/Getting-Started)** - Installation and first steps
- **[[Usage Guide](https://github.com/PaulTiffany/paleae/wiki/Usage-Guide)](https://github.com/PaulTiffany/paleae/wiki/Usage-Guide)** - Command-line options and examples  
- **[[Configuration](https://github.com/PaulTiffany/paleae/wiki/Configuration)](https://github.com/PaulTiffany/paleae/wiki/Configuration)** - `.paleaeignore` setup and profiles
- **[[Output Format](https://github.com/PaulTiffany/paleae/wiki/Output-Format)](https://github.com/PaulTiffany/paleae/wiki/Output-Format)** - Understanding JSON/JSONL structure
- **[[Advanced Usage](https://github.com/PaulTiffany/paleae/wiki/Advanced-Usage)](https://github.com/PaulTiffany/paleae/wiki/Advanced-Usage)** - Power user features and workflows
- **[[Troubleshooting](https://github.com/PaulTiffany/paleae/wiki/Troubleshooting)](https://github.com/PaulTiffany/paleae/wiki/Troubleshooting)** - Common issues and solutions
- **[[API Reference](https://github.com/PaulTiffany/paleae/wiki/API-Reference)](https://github.com/PaulTiffany/paleae/wiki/API-Reference)** - Function documentation for developers
- **[[Contributing](https://github.com/PaulTiffany/paleae/wiki/Contributing)](https://github.com/PaulTiffany/paleae/wiki/Contributing)** - Development setup and guidelines
- **[[Philosophy](https://github.com/PaulTiffany/paleae/wiki/Philosophy)](https://github.com/PaulTiffany/paleae/wiki/Philosophy)** - Design principles and project vision

## Key Features

- **Single File**: Drop `paleae.py` anywhere and run - no dependencies
- **Local-First**: Your code never leaves your machine during scanning
- **AI-Optimized**: Clean JSON/JSONL output with metadata and token estimates
- **Configurable**: Powerful filtering with `.paleaeignore` and regex patterns
- **Reliable**: 100% test coverage, deterministic output, SHA-256 hashes

## Quick Example

```bash
# Download and run
curl -fsSL https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -o paleae.py
python paleae.py

# Creates repo_snapshot.json with your codebase structure
```

## Support

- **Issues**: Report bugs and request features on [[GitHub Issues](https://github.com/PaulTiffany/paleae/issues)](https://github.com/PaulTiffany/paleae/issues)
- **Discussions**: Ask questions in [[GitHub Discussions](https://github.com/PaulTiffany/paleae/discussions)](https://github.com/PaulTiffany/paleae/discussions)
- **Website**: Visit [[paleae.com](https://paleae.com/)](https://paleae.com) for the latest information

---

*Paleae separates the grain from the chaff in your codebase, creating clean snapshots for AI analysis.*