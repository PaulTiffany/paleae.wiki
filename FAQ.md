# Frequently Asked Questions

Common questions and answers about Paleae usage, capabilities, and best practices.

## General Questions

### What is Paleae?

Paleae is a single-file, zero-dependency Python tool that creates structured snapshots of your codebase in JSON or JSONL format. It's designed specifically for AI analysis workflows, helping you prepare your code for LLM processing while maintaining data integrity and providing useful metadata.

### Why is it called "Paleae"?

"Paleae" refers to the chaff that surrounds grain - the protective husks that must be separated to reveal the valuable core. The tool helps you separate the signal from the noise in your repository, creating clean snapshots that highlight what matters for analysis.

### How is Paleae different from other code analysis tools?

Paleae focuses on **preparation**, not analysis. It creates structured data that other tools can consume, rather than performing analysis itself. Key differentiators:

- **Single file**: No dependencies, easy to distribute
- **Local-only**: Your code never leaves your machine  
- **AI-optimized**: Output format designed for LLM consumption
- **Deterministic**: Same input produces identical output
- **Integrity focused**: SHA-256 hashes for verification

## Installation and Setup

### Do I need to install anything?

No! Paleae is a single Python file with zero dependencies. Just download `paleae.py` and run it with Python 3.9+:

```bash
curl -fsSL https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -o paleae.py
python paleae.py
```

### Can I install it with pip?

Package distribution is planned for future releases. For now, direct download is the recommended approach to maintain the zero-dependency philosophy.

### What Python versions are supported?

Python 3.9 and newer. Paleae uses modern Python features like type hints and pathlib extensively.

## Usage Questions

### What files does Paleae include by default?

Paleae includes text files and excludes:
- Binary files (detected by null bytes and UTF-8 decodability)
- Files larger than 10MB
- Common build artifacts (`.git/`, `__pycache__/`, `node_modules/`, etc.)
- Files matching `.paleaeignore` patterns

See the [[Configuration](https://claude.ai/chat/Configuration)](Configuration) page for complete exclusion lists.

### How do I exclude specific files or directories?

Create a `.paleaeignore` file in your project root:

```
# Exclude patterns
*.log
build/
temp_*

# Force include exceptions
!important.log
```

You can also use command-line patterns:
```bash
python paleae.py --exclude "test_" --exclude "deprecated/"
```

### What's the difference between JSON and JSONL output?

- **JSON**: Single object, easier to inspect, better for smaller repos
- **JSONL**: One object per line, streams better, more memory-efficient for large repos

```bash
python paleae.py -f json    # Single JSON object
python paleae.py -f jsonl   # Line-delimited JSON
```

### How accurate are the token estimates?

Token estimates use a simple 4-character heuristic and are **rough approximations only**. They're useful for:
- Planning LLM context usage
- Comparing relative file sizes
- Filtering decisions

For precise token counts, use actual tokenizers like `tiktoken` for GPT models.

## Technical Questions

### Why does Paleae skip some of my text files?

Common reasons:
1. **File too large**: >10MB limit for performance
2. **Binary detection**: Contains null bytes or isn't valid UTF-8
3. **Permission errors**: Can't read the file
4. **Exclusion patterns**: Matches `.paleaeignore` or CLI exclude patterns

Check the file with:
```bash
file -bi suspicious_file.txt  # Check encoding
ls -la suspicious_file.txt    # Check permissions
```

### Can I process repositories larger than available RAM?

Yes, use JSONL format which streams output:
```bash
python paleae.py -f jsonl --profile ai_optimized -o large_repo.jsonl
```

For extremely large repos, consider chunked processing as shown in [[Advanced Usage](https://claude.ai/chat/Advanced-Usage)](Advanced-Usage).

### How do I verify snapshot integrity?

Every file includes a SHA-256 hash. You can verify content hasn't been corrupted:

```python
import hashlib
import json

with open('repo_snapshot.json') as f:
    data = json.load(f)

for file_obj in data['files']:
    content = file_obj['content']
    expected = file_obj['sha256']
    actual = hashlib.sha256(content.encode('utf-8')).hexdigest()
    if actual != expected:
        print(f"Hash mismatch: {file_obj['path']}")
```

### Can I use Paleae programmatically?

Yes! Import it as a Python module:

```python
import paleae
from pathlib import Path

# Collect files with custom patterns
files = paleae.collect_files(
    Path("."),
    paleae.compile_patterns([r"\.py$"]),  # Include Python files
    paleae.compile_patterns([r"test_"]),  # Exclude test files
    [], []  # No .paleaeignore patterns
)

# Create snapshot
snapshot = paleae.build_snapshot(Path("."), files, {})
```

See [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) for complete documentation.

## AI Integration

### What's the best way to use Paleae with ChatGPT/Claude?

1. Create an AI-optimized snapshot:
   ```bash
   python paleae.py --profile ai_optimized -o ai_context.json
   ```

2. Check the token estimate in the output
3. Upload the JSON file or paste relevant sections
4. Include context like "This is a snapshot of my codebase created with Paleae"

### How do I handle context window limits?

Several strategies:

1. **Use profiles**: `--profile ai_optimized` focuses on core source code
2. **Filter by importance**: Include only changed files or specific modules
3. **Split processing**: Create multiple focused snapshots
4. **Progressive filtering**: Start broad, then narrow down

```bash
# Focus on recent changes
git diff --name-only HEAD~10 | head -20 | tr '\n' '|' | sed 's/|$//' | xargs -I{} python paleae.py --include "({})"

# Focus on core functionality
python paleae.py --include "^src/core/" --exclude "test"
```

### Can I track changes between snapshots?

Yes! SHA-256 hashes make change detection straightforward:

```python
def compare_snapshots(old_path, new_path):
    # Load both snapshots
    with open(old_path) as f: old_data = json.load(f)
    with open(new_path) as f: new_data = json.load(f)
    
    # Compare file hashes
    old_hashes = {f['path']: f['sha256'] for f in old_data['files']}
    new_hashes = {f['path']: f['sha256'] for f in new_data['files']}
    
    added = set(new_hashes.keys()) - set(old_hashes.keys())
    removed = set(old_hashes.keys()) - set(new_hashes.keys())
    modified = {path for path in old_hashes 
               if path in new_hashes and old_hashes[path] != new_hashes[path]}
    
    return {'added': added, 'removed': removed, 'modified': modified}
```

## Performance and Limitations

### How fast is Paleae?

Performance depends on:
- Repository size (number of files)
- File sizes (text processing)
- Storage speed (SSD vs HDD)
- Pattern complexity

Typical performance:
- Small repos (100 files): < 1 second
- Medium repos (1000 files): < 10 seconds  
- Large repos (10k+ files): 1-5 minutes

### What are the size limits?

- **Individual files**: 10MB maximum (configurable in code)
- **Total repository**: No hard limit, but memory usage scales with JSON format
- **Pattern complexity**: Very complex regex patterns may slow processing

### Can Paleae handle monorepos?

Yes, but consider:
- Use JSONL format for memory efficiency
- Use selective patterns to focus on relevant parts
- Consider chunked processing for massive monorepos
- The `ai_optimized` profile helps focus on code vs documentation

### Are there any security considerations?

Paleae is designed with security in mind:
- **No network access**: All processing is local
- **No code execution**: Only reads and analyzes files
- **Single file**: Easy to audit the entire codebase
- **Deterministic**: No random behavior or external dependencies

However:
- Snapshots contain your source code - protect them appropriately
- Binary files are excluded automatically
- Be cautious with sensitive config files in snapshots

## Error Handling

### "No text files found matching criteria"

This usually means your include/exclude patterns are too restrictive:

1. Try the minimal profile: `python paleae.py --profile minimal`
2. Check your `.paleaeignore` file for overly broad patterns
3. Test with simple patterns: `python paleae.py --include ".*"`
4. Verify files exist: `find . -name "*.py" -o -name "*.md" | head -10`

### "Invalid regex" errors

Regex patterns in `--include`/`--exclude` must be valid Python regex:

```bash
# Wrong (shell glob syntax)
python paleae.py --include "*.py"

# Right (regex syntax)
python paleae.py --include ".*\.py$"
```

### Permission errors

If you get permission errors:
1. Check file/directory permissions: `ls -la`
2. Run from a directory you own
3. Avoid system directories
4. On macOS, grant Terminal full disk access if needed

### Out of memory errors

For large repositories:
1. Use JSONL format: `-f jsonl`
2. Use selective patterns to reduce file count
3. Consider the `ai_optimized` profile
4. Process in chunks if necessary

## Best Practices

### What's the recommended workflow?

1. **Start simple**: Run `python paleae.py` to see what you get
2. **Refine with `.paleaeignore`**: Exclude irrelevant files
3. **Choose format**: JSON for inspection, JSONL for large repos
4. **Profile selection**: Use `ai_optimized` for LLM work
5. **Verify output**: Check the summary statistics make sense

### How often should I create snapshots?

Depends on your use case:
- **Development**: Before major changes or releases
- **AI analysis**: When you need to update context
- **Documentation**: When significant features are added
- **Archival**: At project milestones

### Should I commit snapshots to git?

Generally **no** - snapshots can be large and change frequently. Instead:
- Add `*.json` and `*.jsonl` to `.gitignore`
- Create snapshots as needed
- Consider automated generation in CI/CD if required

### How do I choose between profiles?

- **`minimal`**: Good default, includes most text files
- **`ai_optimized`**: Focus on source code and key docs, excludes extensive documentation
- **Custom patterns**: When you need precise control

Start with a profile and add custom `--include`/`--exclude` patterns as needed.

## Integration Questions

### Can I use Paleae in CI/CD pipelines?

Yes! Example GitHub Actions workflow:

```yaml
- name: Create code snapshot  
  run: |
    curl -fsSL https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -o paleae.py
    python paleae.py --profile ai_optimized -f jsonl -o snapshot.jsonl
    
- name: Upload snapshot
  uses: actions/upload-artifact@v3
  with:
    name: code-snapshot
    path: snapshot.jsonl
```

### Does Paleae work with Docker?

Yes, ensure Python is available in the container:

```dockerfile
FROM python:3.9-slim
COPY paleae.py /usr/local/bin/
RUN chmod +x /usr/local/bin/paleae.py
```

### Can I extend Paleae's functionality?

Absolutely! Since it's a single Python file:
- Import it as a module
- Extend the CLI with custom arguments
- Add custom processing logic
- Integrate with other tools

See [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) for programmatic usage examples.

## Troubleshooting

### Still having issues?

1. **Check the version**: `python paleae.py --version`
2. **Read error messages carefully**: They usually indicate the specific problem
3. **Try minimal configuration**: Remove `.paleaeignore`, use default settings
4. **Test on a simple directory**: Create a test repo with just a few files
5. **Check [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)**: Comprehensive debugging guide

### Where to get help?

- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and community help
- **This Wiki**: Comprehensive documentation and examples

When asking for help, include:
- Paleae version
- Python version and OS
- Complete command used
- Full error message
- Example directory structure (if relevant)