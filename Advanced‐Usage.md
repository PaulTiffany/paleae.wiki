# Advanced Usage

Power user workflows and advanced integration patterns for Paleae.

## Workflow Automation

### GitHub Actions Integration

Create automated snapshots on code changes:

```yaml
# .github/workflows/snapshot.yml
name: Create Code Snapshot

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  snapshot:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.9'
    
    - name: Download Paleae
      run: |
        curl -fsSL https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -o paleae.py
        chmod +x paleae.py
    
    - name: Create snapshot
      run: python paleae.py --profile ai_optimized -f jsonl -o snapshot.jsonl
    
    - name: Upload artifact
      uses: actions/upload-artifact@v3
      with:
        name: code-snapshot
        path: snapshot.jsonl
```

### Pre-commit Hook

Automatically create snapshots before commits:

```bash
#!/bin/sh
# .git/hooks/pre-commit

# Create snapshot before commit
python paleae.py --profile ai_optimized -o .git/snapshot_$(date +%Y%m%d_%H%M%S).json

echo "Code snapshot created"
```

### Makefile Integration

```makefile
# Makefile
.PHONY: snapshot clean-snapshots

snapshot:
	python paleae.py --profile ai_optimized -f jsonl -o build/snapshot.jsonl
	@echo "Snapshot saved to build/snapshot.jsonl"

snapshot-for-ai: snapshot
	@echo "Files: $$(jq -r '.meta.summary.total_files' build/snapshot.json)"
	@echo "Tokens: $$(jq -r '.meta.summary.estimated_tokens' build/snapshot.json)"

clean-snapshots:
	rm -f build/snapshot.*
	rm -f repo_snapshot.*
```

## Large Repository Strategies

### Chunked Processing

For massive repositories, process in chunks:

```bash
#!/bin/bash
# chunk_snapshot.sh

# Process different parts separately
python paleae.py --include "^src/core/" -f jsonl -o core_snapshot.jsonl
python paleae.py --include "^src/utils/" -f jsonl -o utils_snapshot.jsonl  
python paleae.py --include "^tests/" -f jsonl -o tests_snapshot.jsonl
python paleae.py --include "\.(md|rst|txt)$" -f jsonl -o docs_snapshot.jsonl

# Combine metadata from first file
echo "Created chunked snapshots:"
ls -la *_snapshot.jsonl
```

### Selective Deep Scanning

Focus on recently changed files:

```bash
#!/bin/bash
# recent_changes.sh

# Get files changed in last 7 days
RECENT_FILES=$(git log --since="7 days ago" --name-only --pretty=format: | sort -u | tr '\n' '|')

# Create pattern from recent files
if [ -n "$RECENT_FILES" ]; then
    PATTERN="${RECENT_FILES%|}"  # Remove trailing |
    python paleae.py --include "($PATTERN)" -o recent_changes.json
    echo "Snapshot of recently changed files created"
else
    echo "No recent changes found"
fi
```

### Progressive Filtering

Start broad, then narrow down:

```bash
# Stage 1: Count files by type
python paleae.py --include "\.py$" | grep "Files:" 
python paleae.py --include "\.js$" | grep "Files:"
python paleae.py --include "\.md$" | grep "Files:"

# Stage 2: Focus on largest contributors
python paleae.py --include "\.py$" --exclude "test_" -f jsonl -o python_core.jsonl

# Stage 3: Add documentation if tokens allow
python paleae.py --include "\.(py|md)$" --exclude "test_" -f jsonl -o python_with_docs.jsonl
```

## Multi-Repository Management

### Repository Collection Script

```python
#!/usr/bin/env python3
"""
Multi-repo snapshot creator
"""
import subprocess
import json
import os
from pathlib import Path

REPOS = [
    "/path/to/frontend",
    "/path/to/backend", 
    "/path/to/shared-lib"
]

def create_multi_repo_snapshot():
    all_snapshots = []
    
    for repo_path in REPOS:
        if not Path(repo_path).exists():
            continue
            
        print(f"Processing {repo_path}...")
        
        # Create individual snapshot
        output = f"{Path(repo_path).name}_snapshot.json"
        cmd = [
            "python", "paleae.py", 
            repo_path,
            "--profile", "ai_optimized",
            "-o", output
        ]
        
        try:
            subprocess.run(cmd, check=True, capture_output=True)
            
            # Load and store
            with open(output) as f:
                snapshot = json.load(f)
                all_snapshots.append({
                    "repo_name": Path(repo_path).name,
                    "repo_path": repo_path,
                    "snapshot": snapshot
                })
                
            os.remove(output)  # Clean up individual file
            
        except subprocess.CalledProcessError as e:
            print(f"Error processing {repo_path}: {e}")
    
    # Save combined snapshot
    combined = {
        "meta": {
            "tool": "multi-repo-paleae",
            "timestamp": all_snapshots[0]["snapshot"]["meta"]["timestamp"] if all_snapshots else None,
            "repositories": len(all_snapshots)
        },
        "repositories": all_snapshots
    }
    
    with open("multi_repo_snapshot.json", "w") as f:
        json.dump(combined, f, indent=2)
    
    print(f"Combined snapshot saved with {len(all_snapshots)} repositories")

if __name__ == "__main__":
    create_multi_repo_snapshot()
```

## AI Integration Patterns

### Token Budget Management

```python
def optimize_for_context_window(snapshot_path, max_tokens=100000):
    """
    Optimize snapshot for LLM context windows
    """
    import json
    from collections import defaultdict
    
    with open(snapshot_path) as f:
        data = json.load(f)
    
    if data['meta']['summary']['estimated_tokens'] <= max_tokens:
        return data  # Already fits
    
    # Strategy 1: Remove test files first
    non_test_files = [f for f in data['files'] if 'test' not in f['path'].lower()]
    
    # Strategy 2: Prioritize by file type
    priority_extensions = ['.py', '.js', '.ts', '.go', '.rs', '.java', '.cpp']
    priority_files = []
    other_files = []
    
    for file_obj in non_test_files:
        path = file_obj['path']
        ext = '.' + path.split('.')[-1] if '.' in path else ''
        
        if ext in priority_extensions:
            priority_files.append(file_obj)
        else:
            other_files.append(file_obj)
    
    # Strategy 3: Fill up to token budget
    selected_files = []
    token_count = 0
    
    # Add priority files first
    for file_obj in sorted(priority_files, key=lambda x: x['estimated_tokens']):
        if token_count + file_obj['estimated_tokens'] <= max_tokens:
            selected_files.append(file_obj)
            token_count += file_obj['estimated_tokens']
    
    # Add other files if space remains
    for file_obj in sorted(other_files, key=lambda x: x['estimated_tokens']):
        if token_count + file_obj['estimated_tokens'] <= max_tokens:
            selected_files.append(file_obj)
            token_count += file_obj['estimated_tokens']
    
    # Update snapshot
    data['files'] = selected_files
    data['meta']['summary']['total_files'] = len(selected_files)
    data['meta']['summary']['total_chars'] = sum(f['size_chars'] for f in selected_files)
    data['meta']['summary']['estimated_tokens'] = token_count
    
    return data
```

### Context-Aware Filtering

```python
def create_context_aware_snapshot(repo_path, context_type="debug"):
    """
    Create snapshots optimized for specific use cases
    """
    import subprocess
    
    profiles = {
        "debug": {
            "include": [r"\.py$", r"\.js$", r"\.ts$"],
            "exclude": [r"test_", r"\.min\.js$", r"node_modules/"]
        },
        "documentation": {
            "include": [r"\.(md|rst|txt)$", r"README", r"CHANGELOG"],
            "exclude": [r"node_modules/", r"build/"]
        },
        "architecture": {
            "include": [r"\.py$", r"\.go$", r"\.rs$", r"\.java$"],
            "exclude": [r"test_", r"example", r"demo"]
        },
        "config": {
            "include": [r"\.(toml|yaml|yml|json|ini|cfg)$", r"Dockerfile", r"Makefile"],
            "exclude": [r"node_modules/", r"\.git/"]
        }
    }
    
    if context_type not in profiles:
        raise ValueError(f"Unknown context type: {context_type}")
    
    profile = profiles[context_type]
    cmd = ["python", "paleae.py", repo_path]
    
    for pattern in profile["include"]:
        cmd.extend(["--include", pattern])
    
    for pattern in profile["exclude"]:
        cmd.extend(["--exclude", pattern])
    
    cmd.extend(["-o", f"{context_type}_snapshot.json"])
    
    subprocess.run(cmd, check=True)
    print(f"Created {context_type} snapshot")
```

## Performance Optimization

### Parallel Processing

```python
import concurrent.futures
import subprocess
from pathlib import Path

def create_snapshot_chunk(args):
    """Create snapshot for a chunk of patterns"""
    include_pattern, output_file = args
    
    cmd = [
        "python", "paleae.py",
        "--include", include_pattern,
        "-f", "jsonl",
        "-o", output_file
    ]
    
    try:
        result = subprocess.run(cmd, check=True, capture_output=True, text=True)
        return output_file, True, ""
    except subprocess.CalledProcessError as e:
        return output_file, False, str(e)

def parallel_snapshot_creation():
    """Create multiple snapshots in parallel"""
    
    patterns = [
        (r"\.py$", "python_files.jsonl"),
        (r"\.js$", "javascript_files.jsonl"), 
        (r"\.md$", "markdown_files.jsonl"),
        (r"\.(yaml|yml|toml)$", "config_files.jsonl")
    ]
    
    with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
        futures = [executor.submit(create_snapshot_chunk, args) for args in patterns]
        
        for future in concurrent.futures.as_completed(futures):
            filename, success, error = future.result()
            if success:
                print(f"✓ Created {filename}")
            else:
                print(f"✗ Failed to create {filename}: {error}")
```

### Memory-Efficient Processing

```python
def stream_process_jsonl(jsonl_path, processor_func):
    """
    Process large JSONL files without loading everything into memory
    """
    import json
    
    with open(jsonl_path) as f:
        for line_num, line in enumerate(f, 1):
            try:
                obj = json.loads(line)
                processor_func(obj, line_num)
            except json.JSONDecodeError as e:
                print(f"Invalid JSON on line {line_num}: {e}")
            except Exception as e:
                print(f"Error processing line {line_num}: {e}")

# Example processor
def analyze_file_sizes(obj, line_num):
    if obj.get('type') == 'file':
        size = obj.get('size_chars', 0)
        if size > 10000:  # Files over 10KB
            print(f"Large file: {obj['path']} ({size:,} chars)")

# Usage
stream_process_jsonl('large_repo.jsonl', analyze_file_sizes)
```

## Custom Output Formats

### Convert to Different Formats

```python
def convert_to_markdown_report(snapshot_path):
    """Convert snapshot to markdown documentation"""
    import json
    from collections import defaultdict
    
    with open(snapshot_path) as f:
        data = json.load(f)
    
    # Group by directory
    by_dir = defaultdict(list)
    for file_obj in data['files']:
        dir_path = '/'.join(file_obj['path'].split('/')[:-1]) or '.'
        by_dir[dir_path].append(file_obj)
    
    # Generate markdown
    md_content = f"""# Code Snapshot Report

Generated: {data['meta']['timestamp']}
Repository: {data['meta']['root_directory']}
Total Files: {data['meta']['summary']['total_files']:,}
Total Characters: {data['meta']['summary']['total_chars']:,}
Estimated Tokens: {data['meta']['summary']['estimated_tokens']:,}

## Directory Structure

"""
    
    for dir_path in sorted(by_dir.keys()):
        files = by_dir[dir_path]
        md_content += f"\n### {dir_path}/\n\n"
        
        for file_obj in sorted(files, key=lambda x: x['path']):
            filename = file_obj['path'].split('/')[-1]
            size = file_obj['size_chars']
            tokens = file_obj['estimated_tokens']
            md_content += f"- **{filename}** ({size:,} chars, ~{tokens} tokens)\n"
    
    # Save report
    with open('snapshot_report.md', 'w') as f:
        f.write(md_content)
    
    print("Markdown report saved to snapshot_report.md")
```

### Export to Database

```python
def export_to_sqlite(snapshot_path, db_path="snapshots.db"):
    """Export snapshot to SQLite for querying"""
    import sqlite3
    import json
    import hashlib
    
    conn = sqlite3.connect(db_path)
    
    # Create schema
    conn.execute("""
        CREATE TABLE IF NOT EXISTS snapshots (
            id TEXT PRIMARY KEY,
            timestamp TEXT,
            root_directory TEXT,
            total_files INTEGER,
            total_chars INTEGER,
            estimated_tokens INTEGER
        )
    """)
    
    conn.execute("""
        CREATE TABLE IF NOT EXISTS files (
            snapshot_id TEXT,
            path TEXT,
            content_hash TEXT,
            size_chars INTEGER,
            estimated_tokens INTEGER,
            file_extension TEXT,
            directory TEXT,
            PRIMARY KEY (snapshot_id, path),
            FOREIGN KEY (snapshot_id) REFERENCES snapshots(id)
        )
    """)
    
    # Load and insert data
    with open(snapshot_path) as f:
        data = json.load(f)
    
    # Create snapshot ID from timestamp + root
    snapshot_id = hashlib.md5(
        f"{data['meta']['timestamp']}{data['meta']['root_directory']}".encode()
    ).hexdigest()
    
    conn.execute("""
        INSERT OR REPLACE INTO snapshots 
        (id, timestamp, root_directory, total_files, total_chars, estimated_tokens)
        VALUES (?, ?, ?, ?, ?, ?)
    """, (
        snapshot_id,
        data['meta']['timestamp'],
        data['meta']['root_directory'], 
        data['meta']['summary']['total_files'],
        data['meta']['summary']['total_chars'],
        data['meta']['summary']['estimated_tokens']
    ))
    
    # Insert files
    for file_obj in data['files']:
        path = file_obj['path']
        directory = '/'.join(path.split('/')[:-1]) or '.'
        extension = '.' + path.split('.')[-1] if '.' in path else ''
        
        conn.execute("""
            INSERT OR REPLACE INTO files
            (snapshot_id, path, content_hash, size_chars, estimated_tokens, file_extension, directory)
            VALUES (?, ?, ?, ?, ?, ?, ?)
        """, (
            snapshot_id,
            path,
            file_obj['sha256'],
            file_obj['size_chars'], 
            file_obj['estimated_tokens'],
            extension,
            directory
        ))
    
    conn.commit()
    conn.close()
    print(f"Exported snapshot to {db_path}")

# Query examples
def query_snapshots(db_path="snapshots.db"):
    conn = sqlite3.connect(db_path)
    
    # Largest files across all snapshots
    result = conn.execute("""
        SELECT path, size_chars, estimated_tokens 
        FROM files 
        ORDER BY size_chars DESC 
        LIMIT 10
    """).fetchall()
    
    print("Largest files:")
    for path, chars, tokens in result:
        print(f"  {path}: {chars:,} chars, ~{tokens} tokens")
    
    conn.close()
```

## Monitoring and Metrics

### Snapshot Comparison

```python
def compare_snapshots(old_path, new_path):
    """Compare two snapshots and show changes"""
    import json
    
    with open(old_path) as f:
        old_data = json.load(f)
    with open(new_path) as f:
        new_data = json.load(f)
    
    old_files = {f['path']: f['sha256'] for f in old_data['files']}
    new_files = {f['path']: f['sha256'] for f in new_data['files']}
    
    added = set(new_files.keys()) - set(old_files.keys())
    removed = set(old_files.keys()) - set(new_files.keys())
    
    modified = []
    for path in set(old_files.keys()) & set(new_files.keys()):
        if old_files[path] != new_files[path]:
            modified.append(path)
    
    print(f"Changes between snapshots:")
    print(f"  Added: {len(added)} files")
    print(f"  Removed: {len(removed)} files") 
    print(f"  Modified: {len(modified)} files")
    
    if added:
        print(f"\nAdded files:")
        for path in sorted(added)[:10]:
            print(f"  + {path}")
        if len(added) > 10:
            print(f"  ... and {len(added) - 10} more")
    
    if modified:
        print(f"\nModified files:")
        for path in sorted(modified)[:10]:
            print(f"  ~ {path}")
        if len(modified) > 10:
            print(f"  ... and {len(modified) - 10} more")
```

These advanced patterns help you integrate Paleae into sophisticated development workflows and handle edge cases that arise with large-scale usage.