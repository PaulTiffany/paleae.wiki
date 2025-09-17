<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Output Format</h1>
<p>Paleae generates structured output in JSON or JSONL format, optimized for AI analysis and programmatic processing.</p>
<h2>Format Overview</h2>
<h3>JSON Format (Default)</h3>
<p>Single JSON object containing metadata and all files:</p>
<pre><code class="language-json">{
  "meta": { ... },
  "files": [ ... ]
}
</code></pre>
<p><strong>Best for</strong>: Small to medium repositories, human inspection, tools expecting complete JSON</p>
<h3>JSONL Format</h3>
<p>Line-delimited JSON with one object per line:</p>
<pre><code class="language-jsonl">{"type":"meta","tool":"paleae",...}
{"type":"file","path":"src/main.py",...}
{"type":"file","path":"README.md",...}
</code></pre>
<p><strong>Best for</strong>: Large repositories, streaming processing, memory efficiency</p>
<h2>Metadata Structure</h2>
<p>Every snapshot includes comprehensive metadata in the <code>meta</code> section:</p>
<pre><code class="language-json">{
  "meta": {
    "tool": "paleae",
    "version": "1.2.0",
    "license": "MIT",
    "website": "https://paleae.com",
    "source": "https://github.com/PaulTiffany/paleae",
    "timestamp": "2025-09-17T12:34:56Z",
    "root_directory": "/Users/dev/myproject",
    "ignore_file": {
      "file": ".paleaeignore",
      "present": true,
      "patterns": 5,
      "negations": 2
    },
    "summary": {
      "total_files": 42,
      "total_chars": 156789,
      "estimated_tokens": 39197
    }
  }
}
</code></pre>
<h3>Metadata Fields</h3>

Field | Type | Description
-- | -- | --
tool | string | Always "paleae"
version | string | Paleae version used to generate snapshot
license | string | Tool license (MIT)
website | string | Project website URL
source | string | Source code repository URL
timestamp | string | ISO 8601 UTC timestamp of generation
root_directory | string | Absolute path to scanned directory
ignore_file | object | Information about .paleaeignore file
summary | object | Aggregate statistics


<h3>Path Normalization</h3>
<ul>
<li>Always uses forward slashes (<code>/</code>) regardless of OS</li>
<li>Relative to repository root</li>
<li>No leading slash</li>
<li>Examples: <code>src/main.py</code>, <code>docs/api/readme.md</code>, <code>config.toml</code></li>
</ul>
<h3>Content Handling</h3>
<ul>
<li>All content stored as UTF-8 strings</li>
<li>Original line endings preserved</li>
<li>Files that can't be decoded as UTF-8 are skipped</li>
<li>Empty files (after stripping whitespace) are excluded</li>
</ul>
<h3>Hash Verification</h3>
<p>SHA-256 hashes enable:</p>
<ul>
<li>Content integrity verification</li>
<li>Change detection between snapshots</li>
<li>Deduplication in processing pipelines</li>
</ul>
<pre><code class="language-python">import hashlib

# Verify file content matches hash
def verify_file(file_obj):
    expected = file_obj["sha256"]
    content = file_obj["content"]
    actual = hashlib.sha256(content.encode("utf-8")).hexdigest()
    return actual == expected
</code></pre>
<h2>JSONL Format Details</h2>
<p>In JSONL format, each line is a separate JSON object with a <code>type</code> field:</p>
<h3>Metadata Line</h3>
<pre><code class="language-json">{
  "type": "meta",
  "tool": "paleae",
  "version": "1.2.0",
  "timestamp": "2025-09-17T12:34:56Z",
  "root_directory": "/Users/dev/myproject",
  "ignore_file": {...},
  "summary": {...}
}
</code></pre>
<h3>File Lines</h3>
<pre><code class="language-json">{
  "type": "file",
  "path": "src/main.py",
  "content": "#!/usr/bin/env python3\n...",
  "size_chars": 1247,
  "sha256": "abc123...",
  "estimated_tokens": 311
}
</code></pre>
<h3>Processing JSONL</h3>
<pre><code class="language-python">import json

def process_jsonl(filename):
    with open(filename, 'r') as f:
        for line in f:
            obj = json.loads(line)
            if obj['type'] == 'meta':
                print(f"Processing snapshot from {obj['timestamp']}")
            elif obj['type'] == 'file':
                print(f"File: {obj['path']} ({obj['size_chars']} chars)")
</code></pre>
<h2>Token Estimation</h2>
<p>Paleae includes token estimates for LLM context planning.</p>
<h3>Estimation Algorithm</h3>
<pre><code class="language-python">def token_estimate(text: str) -&gt; int:
    """Estimate tokens using 4-char heuristic."""
    return max(1, len(text) // 4) if text else 0
</code></pre>
<h3>Accuracy Notes</h3>
<ul>
<li><strong>Heuristic only</strong>: Rough approximation, not exact</li>
<li><strong>Conservative</strong>: Usually underestimates actual token count</li>
<li><strong>LLM-specific</strong>: Different models have different tokenizers</li>
<li><strong>Useful for</strong>: Planning, filtering, rough budgeting</li>
</ul>
<h3>Better Token Counting</h3>
<p>For precise token counts, use actual tokenizers:</p>
<pre><code class="language-python"># Example with tiktoken for GPT models
import tiktoken

def accurate_tokens(text, model="gpt-3.5-turbo"):
    enc = tiktoken.encoding_for_model(model)
    return len(enc.encode(text))

# Example with transformers for other models
from transformers import AutoTokenizer

def count_tokens(text, model="microsoft/CodeBERT-base"):
    tokenizer = AutoTokenizer.from_pretrained(model)
    return len(tokenizer.encode(text))
</code></pre>
<h2>Example Processing Scripts</h2>
<h3>Extract All Files</h3>
<pre><code class="language-python">import json

def extract_files(snapshot_path):
    """Extract all files from a JSON snapshot."""
    with open(snapshot_path) as f:
        data = json.load(f)
    
    files = {}
    for file_obj in data['files']:
        files[file_obj['path']] = file_obj['content']
    return files

# Usage
files = extract_files('repo_snapshot.json')
print(f"Found {len(files)} files")
</code></pre>
<h3>Filter by File Type</h3>
<pre><code class="language-python">def filter_by_extension(snapshot_path, extension):
    """Filter files by extension from JSONL."""
    import json
    
    files = []
    with open(snapshot_path) as f:
        for line in f:
            obj = json.loads(line)
            if obj['type'] == 'file' and obj['path'].endswith(extension):
                files.append(obj)
    return files

# Usage
python_files = filter_by_extension('repo_snapshot.jsonl', '.py')
print(f"Found {len(python_files)} Python files")
</code></pre>
<h3>Calculate Statistics</h3>
<pre><code class="language-python">def analyze_snapshot(snapshot_path):
    """Analyze snapshot statistics."""
    import json
    from collections import defaultdict
    
    with open(snapshot_path) as f:
        data = json.load(f)
    
    # By file extension
    by_ext = defaultdict(lambda: {'count': 0, 'chars': 0, 'tokens': 0})
    
    for file_obj in data['files']:
        path = file_obj['path']
        ext = '.' + path.split('.')[-1] if '.' in path else 'no_extension'
        
        by_ext[ext]['count'] += 1
        by_ext[ext]['chars'] += file_obj['size_chars']
        by_ext[ext]['tokens'] += file_obj['estimated_tokens']
    
    # Print report
    print(f"Analysis of {len(data['files'])} files:")
    for ext, stats in sorted(by_ext.items()):
        print(f"  {ext}: {stats['count']} files, {stats['chars']:,} chars, {stats['tokens']:,} tokens")

# Usage
analyze_snapshot('repo_snapshot.json')
</code></pre>
<h2>Validation</h2>
<h3>JSON Schema</h3>
<p>You can validate snapshots against a JSON schema:</p>
<pre><code class="language-json">{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["meta", "files"],
  "properties": {
    "meta": {
      "type": "object",
      "required": ["tool", "version", "timestamp", "summary"],
      "properties": {
        "tool": {"const": "paleae"},
        "version": {"type": "string"},
        "timestamp": {"type": "string", "format": "date-time"},
        "summary": {
          "type": "object",
          "required": ["total_files", "total_chars", "estimated_tokens"],
          "properties": {
            "total_files": {"type": "integer", "minimum": 0},
            "total_chars": {"type": "integer", "minimum": 0},
            "estimated_tokens": {"type": "integer", "minimum": 0}
          }
        }
      }
    },
    "files": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["path", "content", "size_chars", "sha256", "estimated_tokens"],
        "properties": {
          "path": {"type": "string"},
          "content": {"type": "string"},
          "size_chars": {"type": "integer", "minimum": 0},
          "sha256": {"type": "string", "pattern": "^[a-f0-9]{64}$"},
          "estimated_tokens": {"type": "integer", "minimum": 0}
        }
      }
    }
  }
}
</code></pre>
<h3>Content Validation</h3>
<pre><code class="language-python">def validate_snapshot(snapshot_path):
    """Validate snapshot integrity."""
    import json
    import hashlib
    
    with open(snapshot_path) as f:
        data = json.load(f)
    
    errors = []
    
    # Check metadata
    if data['meta']['tool'] != 'paleae':
        errors.append("Invalid tool name")
    
    # Check file hashes
    for i, file_obj in enumerate(data['files']):
        content = file_obj['content']
        expected_hash = file_obj['sha256']
        actual_hash = hashlib.sha256(content.encode('utf-8')).hexdigest()
        
        if actual_hash != expected_hash:
            errors.append(f"Hash mismatch for file {i}: {file_obj['path']}")
        
        if file_obj['size_chars'] != len(content):
            errors.append(f"Size mismatch for file {i}: {file_obj['path']}")
    
    return errors

# Usage
errors = validate_snapshot('repo_snapshot.json')
if errors:
    print("Validation errors:")
    for error in errors:
        print(f"  - {error}")
else:
    print("Snapshot is valid")
</code></pre>
<h2>Integration Examples</h2>
<h3>With LLM APIs</h3>
<pre><code class="language-python">def prepare_for_llm(snapshot_path, max_tokens=100000):
    """Prepare snapshot for LLM consumption."""
    import json
    
    with open(snapshot_path) as f:
        data = json.load(f)
    
    total_tokens = data['meta']['summary']['estimated_tokens']
    if total_tokens &gt; max_tokens:
        # Filter to most important files
        files = sorted(data['files'], 
                      key=lambda x: x['estimated_tokens'], 
                      reverse=True)
        
        selected = []
        used_tokens = 0
        for file_obj in files:
            if used_tokens + file_obj['estimated_tokens'] &lt;= max_tokens:
                selected.append(file_obj)
                used_tokens += file_obj['estimated_tokens']
            else:
                break
        
        data['files'] = selected
        data['meta']['summary']['total_files'] = len(selected)
    
    return data
</code></pre>
<h3>Database Storage</h3>
<pre><code class="language-python">import sqlite3
import json
import hashlib

def store_snapshot(db_path, snapshot_path):
    """Store snapshot in SQLite database."""
    conn = sqlite3.connect(db_path)
    
    # Create tables
    conn.execute('''
        CREATE TABLE IF NOT EXISTS snapshots (
            id INTEGER PRIMARY KEY,
            timestamp TEXT,
            root_directory TEXT,
            total_files INTEGER,
            total_chars INTEGER,
            estimated_tokens INTEGER
        )
    ''')
    
    conn.execute('''
        CREATE TABLE IF NOT EXISTS files (
            id INTEGER PRIMARY KEY,
            snapshot_id INTEGER,
            path TEXT,
            content TEXT,
            size_chars INTEGER,
            sha256 TEXT,
            estimated_tokens INTEGER,
            FOREIGN KEY (snapshot_id) REFERENCES snapshots (id)
        )
    ''')
    
    # Load and insert data
    with open(snapshot_path) as f:
        data = json.load(f)
    
    meta = data['meta']
    snapshot_id = conn.execute('''
        INSERT INTO snapshots (timestamp, root_directory, total_files, total_chars, estimated_tokens)
        VALUES (?, ?, ?, ?, ?)
    ''', (meta['timestamp'], meta['root_directory'], 
          meta['summary']['total_files'], meta['summary']['total_chars'], 
          meta['summary']['estimated_tokens'])).lastrowid
    
    for file_obj in data['files']:
        conn.execute('''
            INSERT INTO files (snapshot_id, path, content, size_chars, sha256, estimated_tokens)
            VALUES (?, ?, ?, ?, ?, ?)
        ''', (snapshot_id, file_obj['path'], file_obj['content'], 
              file_obj['size_chars'], file_obj['sha256'], file_obj['estimated_tokens']))
    
    conn.commit()
    conn.close()
</code></pre>
<p>The structured output format makes Paleae snapshots easy to process programmatically while maintaining human readability and data integrity through checksums.</p></body></html><!--EndFragment-->
</body>
</html>