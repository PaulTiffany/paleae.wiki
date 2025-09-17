# Usage Guide

This guide covers all command-line options and common usage patterns for Paleae.

## Command Syntax

```bash
paleae [-h] [-o OUT] [-f {json,jsonl}] [--profile {minimal,ai_optimized}]
       [--include INCLUDE] [--exclude EXCLUDE] [--version] [--about]
       [directory]
```

## Basic Options

### Directory Selection

```bash
# Snapshot current directory (default)
python paleae.py

# Snapshot specific directory
python paleae.py /path/to/project
python paleae.py ../other-project
python paleae.py ~/work/my-app
```

### Output File

```bash
# Auto-named output (repo_snapshot.json)
python paleae.py

# Custom output filename
python paleae.py -o my_project.json
python paleae.py --out backup/snapshot_2025-09-17.json

# Different directory
python paleae.py -o ../snapshots/project.json
```

### Output Format

```bash
# JSON format (default, good for small-medium repos)
python paleae.py -f json

# JSONL format (better for large repos, streaming)
python paleae.py -f jsonl
python paleae.py --format jsonl -o large_project.jsonl
```

## Filtering Options

### Inclusion Profiles

```bash
# Minimal profile: most text files (default)
python paleae.py --profile minimal

# AI-optimized: source code + key docs only
python paleae.py --profile ai_optimized
```

### Custom Include Patterns

```bash
# Only Python files
python paleae.py --include "\.py$"

# Python and Markdown files
python paleae.py --include "\.py$" --include "\.md$"

# Specific directories
python paleae.py --include "^(src|lib|tests)/"

# Complex pattern
python paleae.py --include "^src/.*\.(py|js|ts)$"
```

### Custom Exclude Patterns

```bash
# Exclude test files
python paleae.py --exclude "test_.*\.py$"

# Exclude multiple patterns
python paleae.py --exclude "deprecated/" --exclude "legacy/"

# Exclude everything with "temp" in path
python paleae.py --exclude "temp"
```

## Common Workflows

### For AI Code Analysis

```bash
# Clean snapshot for AI analysis
python paleae.py --profile ai_optimized -o ai_analysis.json

# Include documentation but exclude tests
python paleae.py --include "^(src|docs)/" --exclude "test" -f jsonl
```

### For Code Review

```bash
# Only source files, no tests or examples
python paleae.py --include "^src/" --exclude "(test|example|demo)" -o review.json
```

### For Documentation Generation

```bash
# Focus on docs and config files
python paleae.py --include "\.(md|rst|txt|toml|yaml|yml)$" -o docs_snapshot.json
```

### For Backup/Archival

```bash
# Comprehensive snapshot with timestamp
python paleae.py --profile minimal -o "backup_$(date +%Y%m%d_%H%M%S).json"
```

### Large Repository Handling

```bash
# Use JSONL for large repos (better memory usage)
python paleae.py -f jsonl --profile ai_optimized -o large_repo.jsonl

# Very selective filtering for huge repos
python paleae.py --include "^src/core/" --exclude "\.(test|spec)\." -f jsonl
```

## Information Commands

### Version Information

```bash
# Show version
python paleae.py --version

# Show detailed project info
python paleae.py --about
```

### Help

```bash
# Show help message
python paleae.py --help
python paleae.py -h
```

## Advanced Combining

### Profile + Custom Filters

```bash
# Start with ai_optimized, add more docs
python paleae.py --profile ai_optimized --include "^docs/guides/"

# Start with minimal, be more aggressive
python paleae.py --profile minimal --exclude "example" --exclude "demo"
```

### Multiple Include/Exclude Patterns

```bash
# Complex multi-pattern filtering
python paleae.py \
  --include "^src/" \
  --include "^tests/" \
  --include "\.md$" \
  --exclude "test_integration" \
  --exclude "deprecated" \
  -o filtered_snapshot.json
```

## Output Examples

### JSON Format Structure

```json
{
  "meta": {
    "tool": "paleae",
    "version": "1.2.0",
    "timestamp": "2025-09-17T12:00:00Z",
    "root_directory": "/Users/dev/myproject",
    "ignore_file": {
      "file": ".paleaeignore", 
      "present": true,
      "patterns": 3,
      "negations": 1
    },
    "summary": {
      "total_files": 15,
      "total_chars": 45230,
      "estimated_tokens": 11307
    }
  },
  "files": [
    {
      "path": "src/main.py",
      "content": "#!/usr/bin/env python3\n...",
      "size_chars": 2847,
      "sha256": "a1b2c3d4...",
      "estimated_tokens": 711
    }
  ]
}
```

### JSONL Format Structure

```jsonl
{"type":"meta","tool":"paleae","version":"1.2.0",...}
{"type":"file","path":"src/main.py","content":"#!/usr/bin/env python3\n...","size_chars":2847,...}
{"type":"file","path":"README.md","content":"# My Project\n...","size_chars":456,...}
```

## Performance Tips

### For Large Repositories

1. **Use JSONL format** - Better memory usage
2. **Be selective** - Use tight include/exclude patterns
3. **Profile first** - Use `ai_optimized` as starting point
4. **Check file count** - Monitor the summary before processing

```bash
# Check what would be included (dry run approach)
python paleae.py --include "^src/" | head -20
```

### Memory Considerations

- JSON format loads everything into memory
- JSONL streams output, uses less memory
- Large files (>10MB) are automatically skipped
- Binary files are automatically excluded

## Error Handling

### Common Error Messages

```bash
# Directory not found
Error: 'nonexistent' is not a directory

# No files found
No text files found matching criteria.

# Invalid regex
Error: Invalid regex '[\': unterminated character set

# Permission denied
Error: Error writing output.json: Permission denied
```

### Troubleshooting Tips

1. **Check directory exists**: `ls -la /path/to/directory`
2. **Test regex patterns**: Use online regex testers
3. **Verify permissions**: `ls -la` in output directory
4. **Check file count**: May need looser include patterns

## Integration Examples

### With AI Tools

```bash
# Create snapshot for Claude/GPT analysis
python paleae.py --profile ai_optimized -o ai_context.json

# For code review with AI
python paleae.py --include "^(src|tests)/" --exclude "test_integration" -f jsonl
```

### With Build Systems

```bash
# In Makefile
snapshot:
	python paleae.py --profile ai_optimized -o build/snapshot.json

# In GitHub Actions
- name: Create code snapshot
  run: python paleae.py -o artifacts/snapshot.json
```

### With Scripts

```bash
#!/bin/bash
# Automated backup script
DATE=$(date +%Y%m%d)
python paleae.py --profile minimal -o "backups/snapshot_$DATE.json"
echo "Snapshot saved to backups/snapshot_$DATE.json"
```

## Best Practices

1. **Start with profiles** - Use `minimal` or `ai_optimized` as base
2. **Use .paleaeignore** - Better than complex CLI patterns  
3. **Test patterns** - Verify include/exclude work as expected
4. **Consider output size** - Use JSONL for large repos
5. **Include metadata** - The SHA-256 hashes help track changes
6. **Version snapshots** - Include timestamps or version tags in filenames