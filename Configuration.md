# Configuration

Paleae provides flexible configuration options to control which files are included in your snapshots.

## .paleaeignore File

The `.paleaeignore` file works similarly to `.gitignore` but with additional features for fine-grained control.

### Basic Syntax

Create a `.paleaeignore` file in your project root:

```
# Comments start with #

# Ignore specific files
config.secret
*.log

# Ignore directories
build/
dist/
__pycache__/

# Ignore patterns
temp_*
*.tmp
```

### Negation with !

Use `!` to force-include files that would otherwise be excluded:

```
# Ignore all log files
*.log

# But keep the important ones
!access.log
!error.log
!important.log

# Ignore entire directories
docs/

# But keep specific documentation
!docs/API.md
!docs/README.md
```

### Pattern Examples

```
# Extension-based exclusions
*.pyc
*.pyo
*.pyd
*.so
*.egg
*.whl

# Directory patterns
node_modules/
.git/
.svn/
__pycache__/
.pytest_cache/

# Specific paths
build/lib/
dist/wheelhouse/
.coverage
htmlcov/

# Wildcards
temp_*
backup_*.sql
test_data_[0-9]*.json

# Complex patterns
**/logs/*.log
src/**/test_*.py
```

### Negation Priority

Negation patterns (`!`) override any exclusion:

```
# This configuration:
*.log          # Excludes all .log files
!important.log # But includes important.log

# Results in: all .log files ignored except important.log
```

## Command-Line Profiles

Paleae includes built-in profiles for common use cases.

### Minimal Profile (Default)

Includes most text files, skips common build artifacts:

```bash
python paleae.py --profile minimal
```

**Includes:** All text files except those in `DEFAULT_SKIP` patterns  
**Excludes:** `.git/`, `__pycache__/`, `node_modules/`, `build/`, `dist/`, etc.

### AI-Optimized Profile

Focuses on source code and essential documentation:

```bash
python paleae.py --profile ai_optimized
```

**Includes:**
- `src/` directory contents
- `tests/` directory contents  
- `pyproject.toml`
- `README.md` or `README.rst`
- `ROADMAP.md`, `CHANGELOG.md`

**Excludes:**
- Everything in minimal profile exclusions
- `docs/` directory

## Custom Patterns

Use `--include` and `--exclude` for fine-grained control.

### Include Patterns

```bash
# Include only Python files
python paleae.py --include "\.py$"

# Include specific directories
python paleae.py --include "^(src|lib|tests)/"

# Multiple include patterns
python paleae.py --include "\.py$" --include "\.md$" --include "^config/"
```

### Exclude Patterns  

```bash
# Exclude test files
python paleae.py --exclude "test_.*\.py$"

# Exclude multiple patterns
python paleae.py --exclude "deprecated/" --exclude "legacy/"

# Complex exclusions
python paleae.py --exclude "(test|spec)_.*\.(py|js)$"
```

### Combining Profiles and Custom Patterns

```bash
# Start with ai_optimized, add documentation
python paleae.py --profile ai_optimized --include "^docs/API/"

# Start with minimal, exclude more aggressively  
python paleae.py --profile minimal --exclude "example" --exclude "demo"
```

## Regex Pattern Guide

Paleae uses Python regex for `--include` and `--exclude` patterns.

### Common Patterns

```regex
# File extensions
\.py$           # Python files
\.(js|ts)$      # JavaScript or TypeScript
\.(md|rst)$     # Documentation files

# Directory matching
^src/           # Files in src/ directory
^(src|lib)/     # Files in src/ or lib/
/tests?/        # Contains 'test' or 'tests' directory

# Filename patterns
test_.*\.py$    # Test files (test_*.py)
.*_test\.py$    # Test files (*_test.py)
(test|spec)_    # Files starting with test_ or spec_

# Complex combinations
^src/.*\.py$    # Python files only in src/
^(?!test_).*\.py$ # Python files NOT starting with test_
```

### Anchoring

- `^` - Start of path
- `$` - End of path
- No anchors - Match anywhere in path

```bash
# These are different:
--include "src"      # Matches paths containing "src"
--include "^src"     # Matches paths starting with "src"  
--include "src$"     # Matches paths ending with "src"
--include "^src$"    # Matches exactly "src"
```

## Configuration Priority

Paleae applies filters in this order:

1. **Default exclusions** (`.git/`, `__pycache__/`, etc.)
2. **CLI exclude patterns** (`--exclude`)
3. **`.paleaeignore` positive patterns** (exclude matching files)
4. **`.paleaeignore` negation patterns** (`!`, force include)
5. **CLI include patterns** (`--include`)
6. **Profile include patterns** (if no CLI includes specified)

### Example Priority Flow

Given this configuration:
```bash
# .paleaeignore contains:
*.log
!important.log

# Command:
python paleae.py --exclude "temp" --include "^src/"
```

Processing order:
1. Exclude `.git/`, `__pycache__/`, etc. (defaults)
2. Exclude paths containing "temp" (CLI)
3. Exclude `*.log` files (paleaeignore)
4. Include `important.log` (negation overrides exclusion)
5. Only include paths starting with "src/" (CLI include)

## Best Practices

### For AI Analysis

```
# .paleaeignore for AI-focused snapshots
# Exclude generated/compiled files
*.pyc
*.pyo
*.so
__pycache__/
build/
dist/

# Exclude large data files
*.csv
*.json
data/
datasets/

# Exclude dependencies
node_modules/
venv/
.venv/

# But keep essential configs
!pyproject.toml
!package.json
!requirements.txt
```

### For Documentation

```bash
# Focus on documentation and source
python paleae.py --include "(\.md$|\.rst$|^src/|^docs/)"
```

### For Code Review

```bash
# Only source files, exclude tests and examples
python paleae.py --include "^src/.*\.py$" --exclude "test" --exclude "example"
```

## Troubleshooting Configuration

### Debug Pattern Matching

Use verbose regex testing:

```python
import re
pattern = re.compile(r"^src/.*\.py$")
test_path = "src/main.py"
print(pattern.search(test_path))  # Should match
```

### Check .paleaeignore Parsing

Look at the metadata in your snapshot:

```json
{
  "meta": {
    "ignore_file": {
      "file": ".paleaeignore",
      "present": true,
      "patterns": 5,
      "negations": 2
    }
  }
}
```

### Common Issues

1. **No files found**: Include patterns may be too restrictive
2. **Too many files**: Exclude patterns may be too permissive  
3. **Unexpected inclusions**: Check negation patterns in `.paleaeignore`
4. **Regex errors**: Validate patterns with Python's `re.compile()`