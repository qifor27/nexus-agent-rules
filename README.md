# 🔗 NexusAgent Rules

<div align="center">

**Agentic-First AI Coding Rules for Production-Ready Development**

*Transform simple prompts into verified, production-ready code*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Cursor%20%7C%20VS%20Code%20%7C%20Windsurf-blue)]()
[![Version](https://img.shields.io/badge/Version-1.0.0-green)]()

[Quick Start](#-quick-start) • [Features](#-features) • [Rules](#-rules) • [Philosophy](#-philosophy) • [Contributing](#-contributing)

</div>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🧠 **Agentic-First Workflow** | Verify → Plan → Act → Validate (like Opus 4.5) |
| ✅ **CLI-First Development** | Always use framework CLIs, never create config files manually |
| 🔍 **Version Verification** | Web search for current package versions before using |
| ❓ **Clarify-First Prompting** | AI checks context first, then asks targeted questions |
| 💭 **Preserved Thinking** | Maintains reasoning context across conversations |
| 🛡️ **Security Rules** | Built-in security best practices for generated code |
| 🌐 **Multi-Platform** | Works with Cursor, VS Code, Windsurf, Claude, Gemini |
| 🔧 **Multi-Language** | Web, Python, Rust, Go, Swift, Flutter, Java, C#, PHP + DevOps |
| ⚠️ **Syntax Trap Prevention** | Common mistakes documented per language |
| 📋 **Git Workflow** | Commit conventions, branching strategies, PR templates |

---

## 🎯 Philosophy

### The Golden Rule: Verify Before You Act

```
1. CHECK   — What exists? What's the current state?
2. VERIFY  — What versions? What CLIs are available?
3. ACT     — Make the change using proper tools
4. VALIDATE — Did it work? Any errors?
```

### What This Prevents

| ❌ Bad Practice | ✅ Good Practice |
|-----------------|------------------|
| Manually create `package.json` | Use `npm init` or `npx create-*` |
| Manually create `pubspec.yaml` | Use `flutter create` |
| Manually create `Cargo.toml` | Use `cargo new` |
| Guess package versions | Web search for latest stable |
| Assume project structure | Check existing files first |

---

## 🚀 Quick Start

### 1. Clone & Copy

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/nexus-agent-rules.git

# Copy rules to your project's .cursor directory
cp -r nexus-agent-rules/rules/* your-project/.cursor/rules/
```

### 2. For Cursor Editor

```bash
# Create .cursor/rules directory in your project
mkdir -p .cursor/rules

# Copy all rules
cp -r nexus-agent-rules/rules/* .cursor/rules/
```

### 3. For VS Code (with Copilot)

```bash
# Copy to .github/copilot-instructions.md
cp nexus-agent-rules/rules/platforms/vscode-copilot.mdc .github/copilot-instructions.md
```

### 4. Configure MCP (Optional)

For enhanced web search and image understanding:

```json
{
  "mcpServers": {
    "minimax": {
      "command": "npx",
      "args": ["-y", "@anthropic/minimax-mcp"],
      "env": {
        "MINIMAX_API_KEY": "your-api-key"
      }
    }
  }
}
```

---

## 📁 Rules

### Core (Always Active)

| File | Description |
|------|-------------|
| `agentic-core.mdc` | Main agentic workflow (Verify → Plan → Act → Validate) |
| `verification.mdc` | Version verification and state checking protocol |
| `clarify-first.mdc` | Ask targeted questions before coding |
| `tools.mdc` | Tool orchestration and usage mastery |
| `thinking.mdc` | Reasoning and context preservation |
| `security.mdc` | Security best practices for generated code |
| `git-workflow.mdc` | Git conventions and workflow rules |

### Language-Specific (Auto-Activate)

| File | Triggers On |
|------|-------------|
| `javascript.mdc` | `*.js`, `*.ts`, `*.mjs` |
| `react.mdc` | `*.jsx`, `*.tsx`, `next.config.*` |
| `vue.mdc` | `*.vue`, `nuxt.config.*` |
| `python.mdc` | `*.py`, `requirements.txt`, `pyproject.toml` |
| `rust.mdc` | `*.rs`, `Cargo.toml` |
| `go.mdc` | `*.go`, `go.mod` |
| `java.mdc` | `*.java`, `pom.xml`, `build.gradle` |
| `csharp.mdc` | `*.cs`, `*.csproj` |
| `php.mdc` | `*.php`, `composer.json` |
| `swift.mdc` | `*.swift`, `Package.swift` |
| `kotlin.mdc` | `*.kt`, `build.gradle.kts` |
| `flutter.mdc` | `*.dart`, `pubspec.yaml` |

### Platform-Specific

| File | Platform |
|------|----------|
| `cursor.mdc` | Cursor Editor (v2.3+) |
| `vscode-copilot.mdc` | VS Code + GitHub Copilot |
| `windsurf.mdc` | Windsurf / Codeium |
| `claude.mdc` | Claude Projects |
| `gemini.mdc` | Gemini / Antigravity |
| `aider.mdc` | Aider CLI |

### DevOps & Infrastructure

| File | Triggers On |
|------|-------------|
| `docker.mdc` | `Dockerfile`, `docker-compose.yml` |
| `kubernetes.mdc` | `*.yaml` (k8s manifests) |
| `terraform.mdc` | `*.tf`, `*.tfvars` |
| `ci-cd.mdc` | `.github/workflows/*`, `.gitlab-ci.yml` |
| `cloud.mdc` | AWS/GCP/Azure configurations |

---

## 🔧 Key Features

### 1. CLI-First Development

Every language rule includes:
- **Pre-development checks**: Verify CLI availability with `--version`
- **Project creation commands**: Never manually create generated files
- **Dependency management**: Use CLI to add packages, not manual editing

```bash
# ✅ Good - Use CLI
npx create-next-app@latest my-app
flutter create my_app
cargo new my-project

# ❌ Bad - Manual creation
# Manually creating package.json, pubspec.yaml, Cargo.toml
```

### 2. Version Verification Protocol

```
Before using ANY package:
1. web_search("[package] latest version [current month year]")
2. If unclear, check official documentation
3. Verify compatibility with project stack
```

### 3. Syntax Trap Prevention

Each language rule documents common mistakes:

**JavaScript/TypeScript:**
```javascript
// ❌ WRONG: forEach with async
items.forEach(async (item) => {
  await process(item); // Doesn't wait!
});

// ✅ RIGHT: Use for...of
for (const item of items) {
  await process(item);
}
```

**Python:**
```python
# ❌ WRONG: Mutable default argument
def append_to(item, target=[]):  # Bug!
    target.append(item)
    return target

# ✅ RIGHT: Use None default
def append_to(item, target=None):
    if target is None:
        target = []
    target.append(item)
    return target
```

**Go:**
```go
// ❌ WRONG: Range loop variable capture
for _, item := range items {
    go func() {
        process(item) // Bug! Captures last value
    }()
}

// ✅ RIGHT: Pass as parameter
for _, item := range items {
    go func(i Item) {
        process(i)
    }(item)
}
```

### 4. Post-Edit Verification

Every language rule includes verification commands:

```bash
# After changes, ALWAYS run:
npm run build          # Web/Node.js
npm run lint           # Linting
npm test               # Tests
flutter analyze        # Flutter
cargo check            # Rust
go build ./...         # Go
python -m py_compile   # Python
```

---

## 🆕 v1.0 Features

### EPIC-Based Task Decomposition

Complex tasks use hierarchical todos:

```
EPIC0: Prerequisites (deps, config, setup)
EPIC1: Feature A
  EPIC1.1: Sub-task A.1
  EPIC1.2: Sub-task A.2
EPIC2: Feature B
...
```

### Date-Aware Searches

All web searches use concrete values:

```
✅ "Next.js 15 stable January 2026"
❌ "{framework} {version} {date}"
```

### Auto Web-Search on Errors

After 4 failed attempts with the same error, automatically searches for solutions.

### Security-First Approach

- Input validation rules
- SQL injection prevention
- XSS protection guidelines
- Secrets management
- HTTPS enforcement

---

## 📂 Project Structure

```
📦 nexus-agent-rules/
├── 📄 README.md
├── 📄 LICENSE
├── 📄 CONTRIBUTING.md
├── 📂 rules/
│   ├── 📂 core/           # Always active
│   ├── 📂 languages/      # Language-specific
│   ├── 📂 platforms/      # Platform-specific
│   └── 📂 devops/         # Infrastructure
├── 📂 mcp/                # MCP configurations
├── 📂 templates/          # Project starters
├── 📂 examples/           # Usage examples
├── 📂 docs/               # Documentation
└── 📂 scripts/            # Helper scripts
```

---

## ⚠️ Critical Warnings

### Never Manually Create These Files

| File | Use Instead |
|------|-------------|
| `package.json` | `npm init` or `npx create-*` |
| `tsconfig.json` | Framework CLI generates this |
| `pubspec.yaml` | `flutter create` |
| `Cargo.toml` | `cargo new` |
| `go.mod` | `go mod init` |
| `.xcodeproj` | Xcode or `swift package init` |

### Always Verify After Actions

```bash
# Check for linting errors
npm run lint

# Check for type errors
npm run build

# Run tests
npm test
```

---

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📚 References

- [Cursor Documentation](https://cursor.sh/docs)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [GitHub Copilot](https://github.com/features/copilot)
- [MiniMax M2](https://www.minimax.chat/)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Made with ❤️ for the AI-powered developer community**

⭐ Star this repo if you find it useful!

</div>
