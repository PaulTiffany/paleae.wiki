# Integration Guide

This guide addresses how Paleae complements existing tools in your development workflow. Rather than replacing your current tools, Paleae is designed to enhance them by providing AI-ready snapshots of your codebase, as outlined in our [Philosophy](Philosophy.md).

[< Back to Wiki Home](Home.md)

## Table of Contents

- [Version Control Systems (Git)](#version-control-systems)
- [Archive Tools (zip, tar)](#archive-tools)
- [Text Processing (grep, ripgrep)](#text-processing-tools)
- [Code Analysis (cloc, SonarQube)](#code-analysis-tools)
- [IDE Context Systems (VS Code, JetBrains)](#ide-context-systems)
- [CI/CD Pipelines (GitHub Actions)](#cicd-pipelines)

---

## Version Control Systems

### Git, Mercurial, SVN

- **What they do:** Track changes, manage branches, enable collaboration.
- **What Paleae adds:** Creates point-in-time, [AI-ready snapshots](Output-Format.md) of your codebase.

#### Integration Strategy

Use Git hooks to automatically generate a snapshot on each commit. This enables you to analyze changes with AI over time without needing to teach the AI about Git internals.

See the [Advanced Usage](Advanced-Usage.md) guide for hook examples.

---

## Archive Tools

### zip, tar, 7z

- **What they do:** Compress and bundle files for storage or transfer.
- **What Paleae adds:** [Filters content](Configuration.md) and adds [structured metadata](Output-Format.md) for analysis.

#### Integration Strategy

When creating a release, generate both a `.zip` archive for users and a `.json` snapshot for automated analysis. The snapshot provides a machine-readable bill of materials that is much easier to parse than an archive.

---

## Text Processing Tools

### grep, ripgrep, ag

- **What they do:** Search for specific patterns within files.
- **What Paleae adds:** Provides the full context of the codebase, not just matching lines.

#### Integration Strategy

Use a fast search tool like `ripgrep` to find relevant files, then pipe the file list to Paleae to create a focused snapshot for deep analysis. This combines the speed of `rg` with the contextual depth of Paleae.

```bash
# Create a snapshot of all Python files containing "TODO" or "FIXME"
rg -l "TODO|FIXME" --type py | python paleae.py --include "$(cat -)"
```

---

## Code Analysis Tools

### cloc, tokei, SonarQube

- **What they do:** Provide quantitative metrics (lines of code, complexity).
- **What Paleae adds:** Provides the raw content for qualitative AI analysis.

#### Integration Strategy

Combine the metrics from `tokei` or `cloc` with a Paleae snapshot to give an AI a complete quantitative and qualitative view of your code. The AI can correlate a high complexity score from SonarQube with the actual code from the snapshot.

---

## IDE Context Systems

### VS Code, JetBrains, GitHub Copilot

- **What they do:** Provide AI assistance within the development environment.
- **What Paleae adds:** Provides vendor-neutral, reproducible, and highly [customizable context](Configuration.md) that can be used with any local or remote AI model.

#### Integration Strategy

Instead of relying on the IDE's automatic (and often opaque) context, use Paleae to generate a precise snapshot for a specific task. This ensures that you, the developer, have full control over the context provided to the AI, a core tenet of the project's [Philosophy](Philosophy.md).

---

## CI/CD Pipelines

### GitHub Actions, Jenkins, GitLab CI

- **What they do:** Automate the build, test, and deployment process.
- **What Paleae adds:** A reliable way to generate consistent codebase snapshots for analysis, reporting, or archival at any stage of the pipeline.

#### Integration Strategy

Add a step in your CI pipeline to generate a snapshot using the [`--profile ai_optimized`](Configuration.md). This snapshot can then be passed to a security scanner, a code reviewer AI, or archived as a build artifact.

See the [Advanced Usage](Advanced-Usage.md) guide for a complete GitHub Actions example.

---
[Home](Home.md) | [Getting Started](Getting-Started.md) | [Usage Guide](Usage-Guide.md) | [Configuration](Configuration.md)
