# Getting Started

This guide will help you get up and running with Paleae in minutes.

## Prerequisites

- Python 3.9+ (check with `python --version`)
- No additional dependencies required

## Installation Options

### Option 1: Direct Download (Recommended)

Download the single file directly:

```bash
curl -fsSL https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -o paleae.py
```

### Option 2: Git Clone

```bash
git clone https://github.com/PaulTiffany/paleae.git
cd paleae
```

### Option 3: PyPI (Coming Soon)

```bash
pip install paleae
```

## Your First Snapshot

1. **Navigate to your project directory:**
   ```bash
   cd /path/to/your/project
   ```

2. **Run Paleae:**
   ```bash
   python paleae.py
   ```

3. **Check the output:**
   ```bash
   ls -la repo_snapshot.json
   ```

That's it! You now have a JSON file containing your entire codebase structure.

## Understanding the Output

Your `repo_snapshot.json` contains:

- **Metadata**: Tool version, timestamp, summary statistics
- **File list**: Each text file with content, path, and SHA-256 hash
- **Token estimates**: Rough token counts for LLM context planning

Example structure:
```json
{
  "meta": {
    "tool": "paleae",
    "version": "1.2.0",
    "timestamp": "2025-09-17T12:00:00Z",
    "summary": {
      "total_files": 42,
      "total_chars": 123456,
      "estimated_tokens": 30864
    }
  },
  "files": [
    {
      "path": "src/main.py",
      "content": "print('hello')",
      "size_chars": 14,
      "sha256": "b94d27b9...",
      "estimated_tokens": 3
    }
  ]
}
```

## Common First Steps

### Filter Out Build Artifacts

Create a `.paleaeignore` file in your project root:

```
# Build and cache directories
build/
dist/
__pycache__/
*.pyc

# Logs and temporary files
*.log
*.tmp

# But keep important files
!important.log
```

### Try Different Output Formats

```bash
# JSONL format (better for large repos)
python paleae.py -f jsonl -o my_project.jsonl

# JSON with specific output location
python paleae.py -o snapshots/my_snapshot.json
```

### Use Profiles for Common Scenarios

```bash
# AI-optimized: only source code and key config files
python paleae.py --profile ai_optimized
```

## Next Steps

- Learn about [[Configuration](https://claude.ai/chat/Configuration)](Configuration) options
- Explore [[Usage Guide](https://claude.ai/chat/Usage-Guide)](Usage-Guide) for advanced features
- Check out [[Output Format](https://claude.ai/chat/Output-Format)](Output-Format) details
- See [[Advanced Usage](https://claude.ai/chat/Advanced-Usage)](Advanced-Usage) for power user workflows

## Getting Help

- Run `python paleae.py --help` for command-line options
- Run `python paleae.py --about` for project information
- Check [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) for common issues