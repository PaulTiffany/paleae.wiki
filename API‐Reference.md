# API Reference

Function and module documentation for developers who want to extend or integrate with Paleae.

## Module Overview

Paleae is designed as a single-file module that can be imported and used programmatically:

```python
import paleae

# Core functions available:
# - token_estimate()
# - is_text_file() 
# - compile_patterns()
# - matches_any()
# - collect_files()
# - build_snapshot()
# - write_output()
```

## Core Functions

### token_estimate(text: str) → int

Estimate token count using 4-character heuristic.

**Parameters:**
- `text`: String content to analyze

**Returns:** Integer token estimate (minimum 1 for non-empty strings)

**Example:**
```python
import paleae

count = paleae.token_estimate("def hello(): pass")
print(count)  # 4 (16 chars / 4)

empty_count = paleae.token_estimate("")
print(empty_count)  # 0
```

### is_text_file(path: Path) → bool

Determine if a file should be treated as text content.

**Parameters:**
- `path`: `pathlib.Path` object to analyze

**Returns:** `True` if file is text, `False` otherwise

**Detection Logic:**
1. Must be a regular file
2. Empty files with text extensions return `True`
3. Files > 10MB return `False`
4. Files with null bytes return `False`
5. Files that can't be UTF-8 decoded return `False`

**Example:**
```python
from pathlib import Path
import paleae

# Test different file types
print(paleae.is_text_file(Path("script.py")))     # True
print(paleae.is_text_file(Path("image.png")))     # False
print(paleae.is_text_file(Path("data.csv")))      # True
print(paleae.is_text_file(Path("binary.exe")))    # False
```

### compile_patterns(patterns: Optional[list[str]]) → list[re.Pattern[str]]

Compile regex patterns with error handling.

**Parameters:**
- `patterns`: List of regex pattern strings, or `None`

**Returns:** List of compiled regex pattern objects

**Raises:** `PaleaeError` if any pattern has invalid regex syntax

**Example:**
```python
import paleae

# Valid patterns
patterns = paleae.compile_patterns([r"\.py$", r"^src/"])
print(len(patterns))  # 2

# Invalid pattern raises error
try:
    paleae.compile_patterns([r"[invalid"])  # Unterminated character set
except paleae.PaleaeError as e:
    print(f"Error: {e}")
```

### matches_any(text: str, patterns: list[re.Pattern[str]]) → bool

Check if text matches any compiled pattern.

**Parameters:**
- `text`: String to test against patterns
- `patterns`: List of compiled regex patterns

**Returns:** `True` if any pattern matches, `False` otherwise

**Example:**
```python
import paleae

patterns = paleae.compile_patterns([r"\.py$", r"test_"])
print(paleae.matches_any("main.py", patterns))      # True
print(paleae.matches_any("test_utils.js", patterns)) # True
print(paleae.matches_any("README.md", patterns))     # False
```

### collect_files() → list[str]

```python
collect_files(
    root: Path,
    inc_patterns: list[re.Pattern[str]],
    exc_patterns: list[re.Pattern[str]], 
    ign_pos_patterns: list[re.Pattern[str]],
    ign_neg_patterns: list[re.Pattern[str]]
) → list[str]
```

Collect files matching filter criteria.

**Parameters:**
- `root`: Root directory to scan
- `inc_patterns`: Include patterns (empty list = include all)
- `exc_patterns`: Exclude patterns
- `ign_pos_patterns`: `.paleaeignore` exclusion patterns
- `ign_neg_patterns`: `.paleaeignore` negation patterns (override exclusions)

**Returns:** Sorted list of relative file paths

**Filter Logic:**
1. Default exclusions + CLI exclusions + `.paleaeignore` exclusions
2. `.paleaeignore` negations override exclusions
3. CLI/profile include patterns filter remaining files
4. Only text files are included

**Example:**
```python
from pathlib import Path
import paleae

root = Path(".")
inc_patterns = paleae.compile_patterns([r"\.py$"])
exc_patterns = paleae.compile_patterns([r"test_"])

files = paleae.collect_files(root, inc_patterns, exc_patterns, [], [])
print(files)  # ['src/main.py', 'utils.py', ...]
```

### build_snapshot() → dict[str, Any]

```python
build_snapshot(
    root: Path, 
    rel_files: list[str], 
    ignore_meta: dict[str, Any]
) → dict[str, Any]
```

Build complete snapshot data structure.

**Parameters:**
- `root`: Root directory path
- `rel_files`: List of relative file paths to include
- `ignore_meta`: Metadata about `.paleaeignore` processing

**Returns:** Complete snapshot dictionary with `meta` and `files` sections

**Example:**
```python
from pathlib import Path
import paleae

root = Path(".")
files = ["src/main.py", "README.md"]
ignore_meta = {
    "file": ".paleaeignore",
    "present": True, 
    "patterns": 2,
    "negations": 1
}

snapshot = paleae.build_snapshot(root, files, ignore_meta)
print(snapshot["meta"]["summary"]["total_files"])  # 2
```

### write_output() → None

```python
write_output(path: Path, data: dict[str, Any], format: str) → None
```

Write snapshot data to file.

**Parameters:**
- `path`: Output file path
- `data`: Snapshot data dictionary
- `format`: Either `"json"` or `"jsonl"`

**Raises:** `PaleaeError` on write errors

**JSON Format:** Single object with `meta` and `files`  
**JSONL Format:** One object per line with `type` field

**Example:**
```python
from pathlib import Path
import paleae

# Assuming you have snapshot data
paleae.write_output(Path("output.json"), snapshot_data, "json")
paleae.write_output(Path("output.jsonl"), snapshot_data, "jsonl")
```

## Utility Functions

### read_paleaeignore(root: Path) → tuple[list[str], list[str]]

Parse `.paleaeignore` file into positive and negative patterns.

**Parameters:**
- `root`: Directory containing `.paleaeignore`

**Returns:** Tuple of `(positive_patterns, negative_patterns)`

**Example:**
```python
from pathlib import Path
import paleae

pos, neg = paleae.read_paleaeignore(Path("."))
print(f"Exclusions: {pos}")  # ['*.log', 'build/']
print(f"Negations: {neg}")   # ['important.log']
```

### _translate_globs_to_regex(globs: list[str]) → list[str]

Convert shell glob patterns to regex patterns.

**Parameters:**
- `globs`: List of glob pattern strings

**Returns:** List of regex pattern strings

**Note:** This is an internal function (prefixed with `_`) but useful for understanding glob conversion.

## Exception Classes

### PaleaeError

Base exception class for all Paleae operations.

```python
class PaleaeError(Exception):
    """Base exception for paleae operations."""
```

**Common scenarios:**
- Invalid regex patterns
- Directory not found
- File system errors
- Write permission errors

**Example:**
```python
import paleae

try:
    patterns = paleae.compile_patterns([r"[invalid"])
except paleae.PaleaeError as e:
    print(f"Paleae error: {e}")
```

## Constants

### Configuration Constants

```python
MAX_SIZE = 10 * 1024 * 1024  # 10MB file size limit
PALEAEIGNORE = ".paleaeignore"  # Ignore file name

TEXT_EXTS = {
    ".py", ".md", ".rst", ".txt", ".json", ".yaml", ".yml", 
    ".toml", ".ini", ".cfg", ".xml", ".csv", ".tsv", ".html", 
    ".css", ".js", ".ts", ".tsx", ".c", ".h", ".cpp", ".hpp", 
    ".java", ".kt", ".go", ".rs", ".rb", ".php", ".sh", ".ps1"
}

DEFAULT_SKIP = [
    r"(^|/)\.(git|hg|svn)($|/)",
    r"(^|/)__pycache__($|/)", 
    # ... more patterns
]

PROFILES = {
    "minimal": {"include": [r".*"], "exclude": DEFAULT_SKIP},
    "ai_optimized": {
        "include": [
            r"^(src|tests)(/.*)?$",
            r"^pyproject\.toml$",
            # ... more patterns
        ],
        "exclude": DEFAULT_SKIP + [r"(^|/)docs/"]
    }
}
```

## Programmatic Usage Examples

### Basic Snapshot Creation

```python
#!/usr/bin/env python3
import paleae
from pathlib import Path

def create_custom_snapshot():
    root = Path(".")
    
    # Define patterns
    inc_patterns = paleae.compile_patterns([r"\.py$", r"\.md$"])
    exc_patterns = paleae.compile_patterns([r"test_", r"__pycache__"])
    
    # Read ignore file
    pos_globs, neg_globs = paleae.read_paleaeignore(root)
    ign_pos = paleae.compile_patterns(paleae._translate_globs_to_regex(pos_globs))
    ign_neg = paleae.compile_patterns(paleae._translate_globs_to_regex(neg_globs))
    
    # Collect files
    files = paleae.collect_files(root, inc_patterns, exc_patterns, ign_pos, ign_neg)
    print(f"Found {len(files)} files")
    
    # Build snapshot
    ignore_meta = {
        "file": paleae.PALEAEIGNORE,
        "present": bool(pos_globs or neg_globs),
        "patterns": len(pos_globs),
        "negations": len(neg_globs)
    }
    
    snapshot = paleae.build_snapshot(root, files, ignore_meta)
    
    # Write output
    paleae.write_output(Path("custom_snapshot.json"), snapshot, "json")
    
    return snapshot

if __name__ == "__main__":
    result = create_custom_snapshot()
    print(f"Created snapshot with {result['meta']['summary']['total_files']} files")
```

### Custom Filter Logic

```python
import paleae
from pathlib import Path

def collect_recently_modified_files(root_dir, days=7):
    """Collect files modified in the last N days"""
    import time
    
    root = Path(root_dir)
    cutoff = time.time() - (days * 24 * 60 * 60)
    recent_files = []
    
    # First, get all potential files
    all_files = paleae.collect_files(root, [], paleae.compile_patterns(paleae.DEFAULT_SKIP), [], [])
    
    # Filter by modification time
    for rel_path in all_files:
        full_path = root / rel_path
        try:
            if full_path.stat().st_mtime > cutoff:
                recent_files.append(rel_path)
        except OSError:
            continue
    
    return recent_files

# Usage
recent = collect_recently_modified_files(".", days=7)
print(f"Found {len(recent)} recently modified files")
```

### File Content Analysis

```python
import paleae
from pathlib import Path
from collections import defaultdict

def analyze_codebase_composition(snapshot_path):
    """Analyze codebase composition from snapshot"""
    import json
    
    with open(snapshot_path) as f:
        data = json.load(f)
    
    stats = {
        'by_extension': defaultdict(lambda: {'count': 0, 'chars': 0, 'tokens': 0}),
        'by_directory': defaultdict(lambda: {'count': 0, 'chars': 0, 'tokens': 0}),
        'largest_files': [],
        'total_functions': 0,
        'total_classes': 0
    }
    
    for file_obj in data['files']:
        path = file_obj['path']
        content = file_obj['content']
        chars = file_obj['size_chars']
        tokens = file_obj['estimated_tokens']
        
        # By extension
        ext = '.' + path.split('.')[-1] if '.' in path else 'no_extension'
        stats['by_extension'][ext]['count'] += 1
        stats['by_extension'][ext]['chars'] += chars
        stats['by_extension'][ext]['tokens'] += tokens
        
        # By directory
        dir_name = '/'.join(path.split('/')[:-1]) or 'root'
        stats['by_directory'][dir_name]['count'] += 1
        stats['by_directory'][dir_name]['chars'] += chars
        stats['by_directory'][dir_name]['tokens'] += tokens
        
        # Largest files
        stats['largest_files'].append({
            'path': path,
            'chars': chars,
            'tokens': tokens
        })
        
        # Simple code analysis for Python files
        if path.endswith('.py'):
            stats['total_functions'] += content.count('def ')
            stats['total_classes'] += content.count('class ')
    
    # Sort largest files
    stats['largest_files'].sort(key=lambda x: x['chars'], reverse=True)
    stats['largest_files'] = stats['largest_files'][:10]
    
    return stats

# Generate report
def print_analysis_report(stats):
    print("Codebase Analysis Report")
    print("=" * 50)
    
    print(f"\nBy File Extension:")
    for ext, data in sorted(stats['by_extension'].items(), 
                           key=lambda x: x[1]['chars'], reverse=True):
        print(f"  {ext}: {data['count']} files, {data['chars']:,} chars, {data['tokens']:,} tokens")
    
    print(f"\nBy Directory:")
    for dir_name, data in sorted(stats['by_directory'].items(),
                                key=lambda x: x[1]['chars'], reverse=True)[:10]:
        print(f"  {dir_name}: {data['count']} files, {data['chars']:,} chars")
    
    print(f"\nLargest Files:")
    for file_info in stats['largest_files']:
        print(f"  {file_info['path']}: {file_info['chars']:,} chars")
    
    if stats['total_functions'] or stats['total_classes']:
        print(f"\nPython Code Stats:")
        print(f"  Functions: {stats['total_functions']:,}")
        print(f"  Classes: {stats['total_classes']:,}")

# Usage
stats = analyze_codebase_composition('repo_snapshot.json')
print_analysis_report(stats)
```

### Integration with Other Tools

```python
import paleae
import subprocess
from pathlib import Path

def create_git_aware_snapshot(repo_path):
    """Create snapshot with Git integration"""
    
    def get_git_info():
        """Get current Git status"""
        try:
            # Get current branch
            branch = subprocess.check_output(
                ['git', 'rev-parse', '--abbrev-ref', 'HEAD'],
                cwd=repo_path, text=True
            ).strip()
            
            # Get commit hash
            commit = subprocess.check_output(
                ['git', 'rev-parse', 'HEAD'],
                cwd=repo_path, text=True
            ).strip()
            
            # Get modified files
            modified = subprocess.check_output(
                ['git', 'diff', '--name-only'],
                cwd=repo_path, text=True
            ).strip().split('\n') if subprocess.check_output(['git', 'diff', '--name-only'], cwd=repo_path, text=True).strip() else []
            
            return {
                'branch': branch,
                'commit': commit,
                'modified_files': modified
            }
        except subprocess.CalledProcessError:
            return None
    
    root = Path(repo_path)
    git_info = get_git_info()
    
    # Standard snapshot creation
    inc_patterns = paleae.compile_patterns([r".*"])  # Include all
    exc_patterns = paleae.compile_patterns(paleae.DEFAULT_SKIP)
    
    files = paleae.collect_files(root, inc_patterns, exc_patterns, [], [])
    
    ignore_meta = {
        "file": paleae.PALEAEIGNORE,
        "present": (root / paleae.PALEAEIGNORE).exists(),
        "patterns": 0,
        "negations": 0
    }
    
    snapshot = paleae.build_snapshot(root, files, ignore_meta)
    
    # Add Git information to metadata
    if git_info:
        snapshot['meta']['git'] = git_info
        
        # Mark modified files
        modified_set = set(git_info['modified_files'])
        for file_obj in snapshot['files']:
            file_obj['git_modified'] = file_obj['path'] in modified_set
    
    return snapshot

# Usage
snapshot = create_git_aware_snapshot('.')
if 'git' in snapshot['meta']:
    print(f"Branch: {snapshot['meta']['git']['branch']}")
    print(f"Commit: {snapshot['meta']['git']['commit'][:8]}")
    
    modified_count = sum(1 for f in snapshot['files'] if f.get('git_modified'))
    print(f"Modified files in snapshot: {modified_count}")
```

## CLI Integration

### Extending the Command Line

```python
import paleae
import argparse

def create_extended_cli():
    """Example of extending Paleae's CLI"""
    
    parser = argparse.ArgumentParser(description="Extended Paleae with custom features")
    
    # Use Paleae's parser as base
    base_parser = paleae.create_parser()
    
    # Add custom arguments
    parser.add_argument('--analyze', action='store_true', 
                       help='Analyze codebase composition')
    parser.add_argument('--git-info', action='store_true',
                       help='Include Git information')
    parser.add_argument('--max-tokens', type=int, default=100000,
                       help='Maximum token budget')
    
    # Copy base arguments
    for action in base_parser._actions:
        if action.dest not in ['help', 'version']:
            parser.add_argument(*action.option_strings, 
                              dest=action.dest,
                              help=action.help,
                              **{k: v for k, v in vars(action).items() 
                                 if k not in ['option_strings', 'dest', 'help']})
    
    return parser

def extended_main():
    """Extended main function with custom features"""
    parser = create_extended_cli()
    args = parser.parse_args()
    
    # Run standard Paleae logic first
    exit_code = paleae.main()
    
    if exit_code != 0:
        return exit_code
    
    # Add custom processing
    if args.analyze:
        stats = analyze_codebase_composition('repo_snapshot.json')
        print_analysis_report(stats)
    
    if args.git_info:
        # Re-create snapshot with Git info
        snapshot = create_git_aware_snapshot(args.directory or '.')
        paleae.write_output(Path('repo_snapshot_with_git.json'), snapshot, 'json')
        print("Created snapshot with Git information")
    
    return 0

if __name__ == "__main__":
    import sys
    sys.exit(extended_main())
```

## Error Handling Patterns

### Robust File Processing

```python
import paleae
from pathlib import Path
import logging

def robust_snapshot_creation(root_path, max_retries=3):
    """Create snapshot with comprehensive error handling"""
    
    logging.basicConfig(level=logging.INFO)
    logger = logging.getLogger(__name__)
    
    def safe_collect_files(attempt=1):
        try:
            root = Path(root_path).resolve()
            inc_patterns = paleae.compile_patterns([r".*"])
            exc_patterns = paleae.compile_patterns(paleae.DEFAULT_SKIP)
            
            return paleae.collect_files(root, inc_patterns, exc_patterns, [], [])
            
        except paleae.PaleaeError as e:
            logger.error(f"Paleae error on attempt {attempt}: {e}")
            if attempt < max_retries:
                logger.info(f"Retrying... ({attempt + 1}/{max_retries})")
                return safe_collect_files(attempt + 1)
            raise
        except Exception as e:
            logger.error(f"Unexpected error: {e}")
            raise
    
    def safe_build_snapshot(files):
        try:
            root = Path(root_path).resolve()
            ignore_meta = {"file": paleae.PALEAEIGNORE, "present": False, "patterns": 0, "negations": 0}
            
            return paleae.build_snapshot(root, files, ignore_meta)
            
        except Exception as e:
            logger.error(f"Error building snapshot: {e}")
            # Create minimal snapshot with just metadata
            return {
                "meta": {
                    "tool": "paleae",
                    "version": paleae.__version__,
                    "error": str(e),
                    "summary": {"total_files": 0, "total_chars": 0, "estimated_tokens": 0}
                },
                "files": []
            }
    
    try:
        logger.info(f"Starting snapshot creation for {root_path}")
        files = safe_collect_files()
        logger.info(f"Collected {len(files)} files")
        
        snapshot = safe_build_snapshot(files)
        
        output_path = Path("robust_snapshot.json")
        paleae.write_output(output_path, snapshot, "json")
        logger.info(f"Snapshot saved to {output_path}")
        
        return snapshot
        
    except Exception as e:
        logger.error(f"Failed to create snapshot: {e}")
        return None

# Usage
snapshot = robust_snapshot_creation(".")
if snapshot:
    print(f"Success: {snapshot['meta']['summary']['total_files']} files")
else:
    print("Failed to create snapshot")
```

## Testing Integration

### Unit Test Helpers

```python
import paleae
import tempfile
import json
from pathlib import Path

def create_test_repository():
    """Create a temporary test repository structure"""
    
    temp_dir = tempfile.mkdtemp()
    root = Path(temp_dir)
    
    # Create test files
    (root / "src").mkdir()
    (root / "src" / "main.py").write_text("print('hello')")
    (root / "src" / "utils.py").write_text("def helper(): pass")
    
    (root / "tests").mkdir()
    (root / "tests" / "test_main.py").write_text("assert True")
    
    (root / "README.md").write_text("# Test Project")
    (root / "data.bin").write_bytes(b"\x00\x01\x02")  # Binary file
    
    (root / ".paleaeignore").write_text("*.bin\n!important.bin")
    
    return root

def test_paleae_functions():
    """Test Paleae functions with known data"""
    
    # Test token estimation
    assert paleae.token_estimate("hello") == 1
    assert paleae.token_estimate("hello world test") == 4
    assert paleae.token_estimate("") == 0
    
    # Test pattern compilation
    patterns = paleae.compile_patterns([r"\.py$", r"^src/"])
    assert len(patterns) == 2
    
    # Test pattern matching
    assert paleae.matches_any("main.py", patterns) == True
    assert paleae.matches_any("src/utils.py", patterns) == True
    assert paleae.matches_any("README.md", patterns) == False
    
    print("All function tests passed")

def test_full_workflow():
    """Test complete Paleae workflow"""
    
    # Create test repo
    root = create_test_repository()
    
    try:
        # Test file collection
        inc_patterns = paleae.compile_patterns([r".*"])
        exc_patterns = paleae.compile_patterns(paleae.DEFAULT_SKIP)
        
        files = paleae.collect_files(root, inc_patterns, exc_patterns, [], [])
        
        # Should find Python files and README, but not .bin files
        expected_files = {"src/main.py", "src/utils.py", "tests/test_main.py", "README.md"}
        actual_files = set(files)
        
        assert expected_files.issubset(actual_files), f"Missing files: {expected_files - actual_files}"
        
        # Test snapshot creation
        ignore_meta = {"file": ".paleaeignore", "present": True, "patterns": 1, "negations": 1}
        snapshot = paleae.build_snapshot(root, files, ignore_meta)
        
        assert snapshot["meta"]["tool"] == "paleae"
        assert snapshot["meta"]["summary"]["total_files"] >= 4
        
        # Test output
        output_path = root / "test_output.json"
        paleae.write_output(output_path, snapshot, "json")
        
        # Verify output
        with open(output_path) as f:
            loaded_snapshot = json.load(f)
        
        assert loaded_snapshot["meta"]["tool"] == "paleae"
        
        print("Full workflow test passed")
        
    finally:
        # Cleanup
        import shutil
        shutil.rmtree(root)

if __name__ == "__main__":
    test_paleae_functions()
    test_full_workflow()
    print("All tests passed!")
```

This API reference provides comprehensive documentation for developers who want to use Paleae programmatically or extend its functionality. The examples show real-world integration patterns and error handling approaches.