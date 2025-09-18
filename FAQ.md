# Frequently Asked Questions

Common questions and answers about Paleae usage, capabilities, and best practices.

## General

### What is Paleae?
Paleae is a single-file, zero-dependency Python tool that creates structured snapshots of your codebase in JSON or JSONL format. It's designed for AI analysis workflows, helping you prepare code for LLM processing.

### How is it different from other tools?
Paleae focuses on **preparation**, not analysis. Its key differentiators are:
- **Single file**: No dependencies, easy to distribute.
- **Local-only**: Your code never leaves your machine.
- **AI-optimized**: The output is designed for LLM consumption. See the [Output Format](Output-Format.md) guide for details.
- **Deterministic**: Same input produces identical output, which is explained in the [Philosophy](Philosophy.md).

## Installation

### Do I need to install anything?
No. Just download `paleae.py` and run it with Python 3.9+. For detailed instructions, see the [Getting Started](Getting-Started.md) guide.
```bash
curl -fsSL https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -o paleae.py
python3 paleae.py
```

## Usage

### What files does Paleae include by default?
Paleae includes text files and excludes binary files, files > 10MB, common build artifacts (`.git/`, `__pycache__/`, etc.), and files matching `.paleaeignore` patterns. See the [Configuration](Configuration.md) page for a complete list.

### How do I exclude specific files?
Create a `.paleaeignore` file in your project root or use the `--exclude` flag. Both methods are covered in the [Configuration](Configuration.md) guide.
```bash
# Exclude test files via command-line
python paleae.py --exclude "test_.*\.py$"
```

### What's the difference between JSON and JSONL output?
- **JSON**: A single object. Easier to inspect, good for smaller repos.
- **JSONL**: One JSON object per line. Streams better, more memory-efficient for large repos.

Both are detailed in the [Output Format](Output-Format.md) documentation.

### How accurate are the token estimates?
They are **rough approximations** using a 4-character heuristic. They are useful for planning and filtering but not for precise counts. This is also discussed in the [Output Format](Output-Format.md) guide.

## Technical

### Why does Paleae skip some text files?
Common reasons include:
1.  **File is too large** (>10MB).
2.  **Binary detection**: Contains null bytes or isn't valid UTF-8.
3.  **Exclusion patterns**: Matches a rule in `.paleaeignore` or the command line.

See the [Troubleshooting](Troubleshooting.md) guide for more help.

### Can I process repositories larger than RAM?
Yes. Use the JSONL format, which streams output without loading the entire repository into memory. For more strategies, see the [Advanced Usage](Advanced-Usage.md) guide.
```bash
python paleae.py -f jsonl -o large_repo.jsonl
```

### How do I verify snapshot integrity?
Every file includes a SHA-256 hash. You can validate that the content has not been corrupted by recalculating the hash, a concept covered in the [Output Format](Output-Format.md) documentation.

### Can I use Paleae programmatically?
Yes. Import it as a Python module. See the [API Reference](API-Reference.md) for complete documentation and examples.

---
[Home](Home.md) | [Getting Started](Getting-Started.md) | [Usage Guide](Usage-Guide.md) | [Configuration](Configuration.md)