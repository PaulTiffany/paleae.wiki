# Troubleshooting

Common issues and solutions when using Paleae.

## Installation Issues

### "python: command not found"

**Problem**: Python is not installed or not in PATH.

**Solutions**:
```bash
# Check if Python is installed
python3 --version
# or
python --version

# On macOS with Homebrew
brew install python

# On Ubuntu/Debian
sudo apt update && sudo apt install python3

# On Windows, download from python.org
```

### "Permission denied" when downloading

**Problem**: Cannot write paleae.py to current directory.

**Solutions**:
```bash
# Download to a writable location
curl -fsSL https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -o ~/paleae.py

# Or create a tools directory
mkdir -p ~/tools
curl -fsSL https://raw.githubusercontent.com/PaulTiffany/paleae/main/paleae.py -o ~/tools/paleae.py
```

## Runtime Issues

### "No text files found matching criteria"

**Problem**: Paleae isn't finding any files to include.

**Debugging steps**:
1. Check if directory contains text files:
   ```bash
   find . -name "*.py" -o -name "*.md" -o -name "*.txt" | head -10
   ```

2. Test with minimal filtering:
   ```bash
   python paleae.py --profile minimal
   ```

3. Check your `.paleaeignore` patterns:
   ```bash
   cat .paleaeignore
   ```

**Common causes**:
- Too restrictive `--include` patterns
- Overly broad exclusion patterns
- All files are binary or too large (>10MB)
- Permission issues reading files

**Solutions**:
```bash
# Test with very broad include
python paleae.py --include ".*"

# Ignore .paleaeignore temporarily
mv .paleaeignore .paleaeignore.backup
python paleae.py

# Check specific file types
python paleae.py --include "\.(py|js|md|txt)$"
```

### "Invalid regex" errors

**Problem**: Regex pattern syntax errors.

**Examples of invalid patterns**:
```bash
# Wrong: unescaped special characters
python paleae.py --include "src/*.py"

# Right: properly escaped
python paleae.py --include "src/.*\.py$"

# Wrong: unterminated character class
python paleae.py --exclude "["

# Right: escaped bracket or proper class
python paleae.py --exclude "\[" 
python paleae.py --exclude "[0-9]"
```

**Testing regex patterns**:
```python
import re
# Test your pattern
pattern = r"^src/.*\.py$"
test_paths = ["src/main.py", "tests/test.py", "src/utils.py"]
compiled = re.compile(pattern)
for path in test_paths:
    print(f"{path}: {bool(compiled.search(path))}")
```

### "Directory not found" errors

**Problem**: Specified directory doesn't exist.

**Solutions**:
```bash
# Check if directory exists
ls -la /path/to/directory

# Use absolute paths to avoid confusion
python paleae.py /home/user/projects/myapp

# Check current directory
pwd
ls -la
```

## File Processing Issues

### Large files being skipped

**Problem**: Files over 10MB are automatically excluded.

**Understanding the limit**:
- Binary files are always skipped
- Text files >10MB are skipped for performance
- This is by design to prevent memory issues

**Solutions**:
```bash
# Check file sizes
find . -type f -size +10M -name "*.py" -o -name "*.md"

# For legitimate large text files, split them or process manually
```

### Unicode/encoding problems

**Problem**: Files with special characters or encoding issues.

**Symptoms**:
- Files unexpectedly excluded
- Garbled content in output
- "UnicodeDecodeError" in debug output

**Solutions**:
```bash
# Check file encoding
file -bi suspicious_file.py

# Paleae uses UTF-8 with error handling
# Files that can't be decoded as UTF-8 are skipped

# Convert files if needed
iconv -f ISO-8859-1 -t UTF-8 old_file.txt > new_file.txt
```

### Binary files being included

**Problem**: Binary files showing up in snapshots.

**This shouldn't happen** - Paleae automatically detects binary files by:
- Checking for null bytes in first 1KB
- Testing UTF-8 decodability
- Using file extension hints

**If it happens**:
```bash
# Check the suspicious file
hexdump -C suspicious_file.txt | head -5

# Exclude manually if needed
python paleae.py --exclude "suspicious_file"
```

## Output Issues

### "Error writing output"

**Problem**: Cannot write to specified output location.

**Common causes**:
- Directory doesn't exist
- Insufficient permissions
- Disk space full
- File in use by another process

**Solutions**:
```bash
# Check parent directory exists
mkdir -p output/snapshots
python paleae.py -o output/snapshots/repo.json

# Check permissions
ls -la output/
chmod 755 output/

# Check disk space
df -h .

# Use a different location
python paleae.py -o ~/Desktop/snapshot.json
```

### Output file is empty or corrupted

**Problem**: Generated JSON/JSONL is empty or invalid.

**Debugging**:
```bash
# Check file size
ls -la repo_snapshot.json

# Validate JSON
python -m json.tool repo_snapshot.json > /dev/null && echo "Valid JSON"

# For JSONL, check line by line
head -1 repo_snapshot.jsonl | python -m json.tool
```

### Out of memory errors

**Problem**: Python runs out of memory processing large repositories.

**Solutions**:
```bash
# Use JSONL format (streams output)
python paleae.py -f jsonl

# Be more selective with includes
python paleae.py --profile ai_optimized -f jsonl

# Process in chunks (split large repos)
python paleae.py --include "^src/" -o src_snapshot.jsonl
python paleae.py --include "^tests/" -o tests_snapshot.jsonl
```

## Performance Issues

### Very slow processing

**Problem**: Paleae takes a long time to run.

**Common causes**:
- Very large repository
- Many binary files being tested
- Network drive or slow storage
- Recursive symlinks

**Solutions**:
```bash
# Use more selective patterns
python paleae.py --profile ai_optimized

# Exclude common slow directories
python paleae.py --exclude "(node_modules|\.git|build|dist)"

# Check for symlink loops
find . -type l | head -10
```

### Memory usage too high

**Problem**: Paleae uses too much RAM.

**Solutions**:
```bash
# Always use JSONL for large repos
python paleae.py -f jsonl

# Be more selective
python paleae.py --include "^(src|lib)/" -f jsonl

# Process directories separately
for dir in src tests lib; do
  python paleae.py --include "^$dir/" -f jsonl -o "${dir}_snapshot.jsonl"
done
```

## Configuration Issues

### .paleaeignore not working

**Problem**: Files are still included despite .paleaeignore patterns.

**Debugging**:
1. Check file location:
   ```bash
   ls -la .paleaeignore
   # Must be in project root, not subdirectory
   ```

2. Check file content:
   ```bash
   cat -A .paleaeignore
   # Look for weird characters or encoding issues
   ```

3. Test patterns manually:
   ```python
   import fnmatch
   # Test your glob pattern
   pattern = "*.log"
   filename = "app.log"
   print(fnmatch.fnmatch(filename, pattern))  # Should be True
   ```

4. Check the metadata in output:
   ```json
   {
     "meta": {
       "ignore_file": {
         "file": ".paleaeignore",
         "present": true,
         "patterns": 3,
         "negations": 1
       }
     }
   }
   ```

**Common issues**:
```bash
# Wrong: using regex in .paleaeignore
.*\.log$    # This is regex, not glob

# Right: using glob patterns
*.log       # This is correct glob syntax
```

### Patterns not matching as expected

**Problem**: Include/exclude patterns don't work as expected.

**Understanding pattern types**:
- `.paleaeignore`: Uses glob patterns (like shell wildcards)
- `--include/--exclude`: Uses Python regex patterns

**Examples**:
```bash
# .paleaeignore (glob patterns)
*.py        # All Python files
src/        # src directory
test_*.py   # Files starting with test_

# CLI (regex patterns)  
--include "\.py$"       # All Python files
--include "^src/"       # Files in src directory
--exclude "test_.*"     # Files starting with test_
```

### Negation patterns not working

**Problem**: `!` patterns in .paleaeignore don't force-include files.

**How negation works**:
1. Exclusion patterns run first
2. Negation patterns (`!`) override exclusions
3. Include patterns apply last

**Example**:
```
# .paleaeignore
*.log        # Exclude all log files
!access.log  # But include access.log
!error.log   # And error.log
```

**Common mistakes**:
```bash
# Wrong: negation without base exclusion
!important.txt    # Does nothing if *.txt isn't excluded

# Right: exclude then negate
*.txt
!important.txt
```

## Integration Issues

### GitHub Actions problems

**Problem**: Paleae doesn't work in CI/CD pipelines.

**Common issues**:
```yaml
# Wrong: Python might not be available
- run: python paleae.py

# Right: Specify Python version
- uses: actions/setup-python@v4
  with:
    python-version: '3.9'
- run: python paleae.py
```

### Docker container issues

**Problem**: Paleae fails in Docker containers.

**Solutions**:
```dockerfile
# Ensure Python is available
FROM python:3.9-slim
COPY paleae.py /usr/local/bin/
RUN chmod +x /usr/local/bin/paleae.py

# Or use Alpine with Python
FROM alpine:latest
RUN apk add --no-cache python3
```

## Platform-Specific Issues

### Windows path issues

**Problem**: Path handling on Windows.

**Common issues**:
- Backslash vs forward slash confusion
- Drive letter handling
- Long path names

**Solutions**:
```bash
# Use forward slashes in patterns (even on Windows)
python paleae.py --include "^src/"

# Not backslashes
python paleae.py --include "^src\\"  # Wrong

# For PowerShell, escape appropriately
python paleae.py --include "^src/"   # Right
```

### macOS permission issues

**Problem**: macOS security restrictions.

**Symptoms**:
- "Operation not permitted" errors
- Files unexpectedly skipped

**Solutions**:
```bash
# Grant Terminal full disk access in System Preferences
# Or run from allowed locations like ~/Desktop

# Check for extended attributes
ls -la@ suspicious_file.py
# Remove quarantine if present
xattr -d com.apple.quarantine paleae.py
```

### Linux permission problems

**Problem**: SELinux or permission restrictions.

**Solutions**:
```bash
# Check SELinux status
sestatus

# Temporarily disable if needed (not recommended for production)
sudo setenforce 0

# Or adjust file contexts
# Better: run from user directory with proper permissions
```

## Advanced Debugging

### Enable verbose output

While Paleae doesn't have a verbose flag, you can debug issues:

```python
# Create a debug version
import sys
sys.path.insert(0, '.')
import paleae

# Test specific functions
root = paleae.Path('.')
files = paleae.collect_files(
    root,
    paleae.compile_patterns([r"\.py$"]),  # include
    paleae.compile_patterns([]),          # exclude  
    [],                                   # ignore positive
    []                                    # ignore negative
)
print(f"Found {len(files)} files: {files[:5]}...")
```

### Check file detection

```python
import paleae
from pathlib import Path

# Test specific file
test_file = Path("suspicious_file.txt")
print(f"Is file: {test_file.is_file()}")
print(f"Is text: {paleae.is_text_file(test_file)}")
print(f"Size: {test_file.stat().st_size}")

# Test binary detection
with test_file.open('rb') as f:
    chunk = f.read(1024)
    print(f"Has null bytes: {b'\\x00' in chunk}")
```

### Pattern matching debug

```python
import re
import paleae

# Test your patterns
patterns = paleae.compile_patterns([r"^src/", r"\.py$"])
test_paths = ["src/main.py", "tests/test.py", "README.md"]

for path in test_paths:
    matches = [p.pattern for p in patterns if p.search(path)]
    print(f"{path}: {matches}")
```

## Getting Help

### Before asking for help

1. **Check the version**: `python paleae.py --version`
2. **Try minimal configuration**: Remove `.paleaeignore`, use default settings
3. **Test with known files**: Try on a simple test directory
4. **Check file permissions**: Ensure you can read the files manually

### Information to include

When reporting issues, include:

1. **Command used**: Exact command line
2. **Environment**: OS, Python version (`python --version`)
3. **Error message**: Complete error output
4. **File structure**: `ls -la` of relevant directories
5. **Configuration**: Contents of `.paleaeignore` if present
6. **Expected vs actual**: What you expected vs what happened

### Where to get help

- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and help
- **Check existing issues**: Your problem might already be solved
- **Read the documentation**: This wiki and the README

### Creating minimal reproducible examples

```bash
# Create test directory
mkdir paleae-debug
cd paleae-debug

# Create test files
echo "print('hello')" > main.py
echo "# Test" > README.md
echo "*.log" > .paleaeignore
echo "debug info" > app.log

# Test paleae
python ../paleae.py

# Share this structure when reporting issues
```