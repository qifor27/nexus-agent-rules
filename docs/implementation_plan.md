# 🚀 AI Agent Rules Framework - Implementation Plan

## Overview

Membuat framework rules untuk AI coding agent yang **lebih baik dan lebih lengkap** dari `advance-minimax-m2-cursor-rules`. Framework ini akan mendukung berbagai platform AI, bukan hanya Cursor, dengan fitur-fitur yang lebih canggih.

---

## 📛 Saran Nama Project & Repository

Berikut 10 saran nama yang cocok untuk project ini:

| No | Nama Project | Repository Name | Keterangan |
|----|--------------|-----------------|------------|
| 1 | **AgentForge** | `agent-forge-rules` | Tempa/bentuk AI agent Anda |
| 2 | **CodePilot Rules** | `codepilot-rules` | Pilot untuk kode AI |
| 3 | **NexusAgent** | `nexus-agent-rules` | Penghubung AI agents |
| 4 | **SynapseCode** | `synapse-code-rules` | Koneksi syaraf AI coding |
| 5 | **PromptoMate** | `promptomate-rules` | Teman prompting AI |
| 6 | **AI Coding Craft** | `ai-coding-craft` | Kerajinan kode AI |
| 7 | **DevMind Rules** | `devmind-rules` | Pikiran developer AI |
| 8 | **CodeSage** | `codesage-rules` | AI yang bijak |
| 9 | **AgentStack** | `agentstack-rules` | Stack lengkap untuk AI |
| 10 | **IntelliForge** | `intelliforge-rules` | Kecerdasan yang ditempa |

> [!TIP]
> **Rekomendasi Teratas**: **AgentForge** atau **NexusAgent** - Keduanya unik, mudah diingat, dan menggambarkan tujuan project dengan baik.

---

## 🎯 Scope & Enhancements

### Fitur dari Reference Repository (Yang Akan Dipertahankan)
- ✅ Agentic-First Workflow (Verify → Plan → Act → Validate)
- ✅ CLI-First Development
- ✅ Version Verification Protocol
- ✅ Clarify-First Prompting
- ✅ Syntax Trap Prevention
- ✅ EPIC-Based Task Decomposition
- ✅ Multi-Language Support

### 🆕 Fitur Baru yang Ditambahkan

| Kategori | Fitur Baru | Deskripsi |
|----------|------------|-----------|
| **Platform** | Multi-Platform Support | Tidak hanya Cursor, tapi juga VS Code, Windsurf, Claude, dll |
| **Model** | Multi-Model Rules | Rules untuk berbagai AI model (GPT-4, Claude, Gemini, Mistral, dll) |
| **Testing** | Auto-Test Protocol | Automated testing workflow yang lebih ketat |
| **Git** | Git Best Practices | Commit conventions, branching, PR templates |
| **Security** | Security Rules | Best practices keamanan untuk generated code |
| **Performance** | Performance Guidelines | Rules untuk kode yang performant |
| **Documentation** | Doc Generation | Auto-generate documentation |
| **Error Handling** | Smart Error Recovery | Retry strategies dan error escalation |
| **Context** | Context Management | Better context window management |
| **Templates** | Project Templates | Quick-start templates untuk berbagai tech stack |

---

## 📁 Proposed File Structure

```
📦 agent-forge-rules/
├── 📄 README.md                     # Main documentation
├── 📄 LICENSE                       # MIT License
├── 📄 CONTRIBUTING.md               # Contribution guidelines
├── 📄 CHANGELOG.md                  # Version history
│
├── 📂 rules/
│   ├── 📂 core/                     # Always active rules
│   │   ├── 📄 agentic-core.mdc      # Main agentic workflow
│   │   ├── 📄 verification.mdc     # Verify before act
│   │   ├── 📄 clarify-first.mdc    # Ask before assume
│   │   ├── 📄 tools.mdc            # Tool orchestration
│   │   ├── 📄 thinking.mdc         # Reasoning preservation
│   │   ├── 📄 security.mdc         # Security best practices [NEW]
│   │   └── 📄 git-workflow.mdc     # Git conventions [NEW]
│   │
│   ├── 📂 languages/                # Language-specific rules
│   │   ├── 📄 javascript.mdc       # JS/TS/Node.js
│   │   ├── 📄 react.mdc            # React/Next.js/Remix
│   │   ├── 📄 vue.mdc              # Vue/Nuxt
│   │   ├── 📄 python.mdc           # Python/FastAPI/Django
│   │   ├── 📄 rust.mdc             # Rust
│   │   ├── 📄 go.mdc               # Go
│   │   ├── 📄 java.mdc             # Java/Spring [NEW]
│   │   ├── 📄 csharp.mdc           # C#/.NET [NEW]
│   │   ├── 📄 php.mdc              # PHP/Laravel [NEW]
│   │   ├── 📄 swift.mdc            # Swift/iOS
│   │   ├── 📄 kotlin.mdc           # Kotlin/Android [NEW]
│   │   └── 📄 flutter.mdc          # Dart/Flutter
│   │
│   ├── 📂 platforms/                # Platform-specific rules [NEW]
│   │   ├── 📄 cursor.mdc           # Cursor Editor
│   │   ├── 📄 vscode-copilot.mdc   # VS Code + GitHub Copilot
│   │   ├── 📄 windsurf.mdc         # Windsurf/Codeium
│   │   ├── 📄 claude.mdc           # Claude Projects
│   │   ├── 📄 gemini.mdc           # Gemini/Antigravity [NEW]
│   │   └── 📄 aider.mdc            # Aider CLI [NEW]
│   │
│   └── 📂 devops/                   # DevOps & Infrastructure
│       ├── 📄 docker.mdc           # Docker/Compose
│       ├── 📄 kubernetes.mdc       # Kubernetes
│       ├── 📄 terraform.mdc        # Terraform/IaC
│       ├── 📄 ci-cd.mdc            # GitHub Actions/GitLab CI
│       └── 📄 cloud.mdc            # AWS/GCP/Azure [NEW]
│
├── 📂 mcp/                          # MCP Configurations
│   ├── 📄 minimax-m2.json          # MiniMax M2 setup
│   ├── 📄 context7.json            # Context7 setup
│   ├── 📄 browser-tools.json       # Browser automation
│   └── 📄 sequential-thinking.json # Sequential thinking [NEW]
│
├── 📂 templates/                    # Project templates [NEW]
│   ├── 📂 next-app/                # Next.js starter
│   ├── 📂 fastapi-app/             # FastAPI starter
│   ├── 📂 flutter-app/             # Flutter starter
│   └── 📂 express-api/             # Express.js API starter
│
├── 📂 examples/                     # Example usage
│   ├── 📄 basic-setup.md           # Basic setup guide
│   └── 📄 advanced-config.md       # Advanced configuration
│
├── 📂 docs/                         # Additional documentation
│   ├── 📄 installation.md          # Installation guide
│   ├── 📄 migration.md             # Migration from other rules
│   └── 📄 troubleshooting.md       # Common issues
│
└── 📂 scripts/                      # Helper scripts [NEW]
    ├── 📄 install.ps1              # Windows installer
    ├── 📄 install.sh               # Unix installer
    └── 📄 update.ps1               # Update script
```

---

## 📋 Implementation Phases

### Phase 1: Foundation ✅
1. Create project directory structure
2. Create `README.md` with comprehensive documentation
3. Create `LICENSE` (MIT)
4. Create `CONTRIBUTING.md`

### Phase 2: Core Rules
1. `rules/core/agentic-core.mdc` - Main workflow
2. `rules/core/verification.mdc` - Verification protocol
3. `rules/core/clarify-first.mdc` - Clarification rules
4. `rules/core/tools.mdc` - Tool mastery
5. `rules/core/thinking.mdc` - Reasoning protocol
6. `rules/core/security.mdc` - Security guidelines
7. `rules/core/git-workflow.mdc` - Git best practices

### Phase 3: Language Rules
Create language-specific rules with:
- CLI commands for the language/framework
- Common syntax traps
- Testing commands
- Best practices

### Phase 4: Platform Rules
Create platform-specific rules for:
- Cursor, VS Code, Windsurf, Claude, Gemini, Aider

### Phase 5: MCP Configurations
Setup MCP configs for:
- MiniMax M2 (web_search, understand_image)
- Context7 (documentation)
- Browser tools (automation)

### Phase 6: Templates & Documentation
1. Create project templates
2. Write migration guides
3. Create troubleshooting docs

---

## ✅ Verification Plan

### Automated Tests (Not Applicable)
> Rules files (`.mdc`) bukan executable code, jadi tidak ada unit tests.

### Manual Verification
1. **Syntax Check**: Pastikan semua file `.mdc` valid markdown dengan frontmatter YAML
2. **Link Check**: Verifikasi semua internal links bekerja
3. **Copy Test**: Test copy rules ke Cursor dan pastikan terdeteksi
4. **Platform Test**: Test pada minimal 2 platform (Cursor + VS Code)

### User Acceptance Testing
Meminta user untuk:
1. Clone repository
2. Copy rules ke editor pilihan
3. Test dengan real coding session
4. Provide feedback

---

## User Review Required

> [!IMPORTANT]
> **Sebelum memulai implementasi, mohon review:**
> 
> 1. **Pilih Nama Project**: Nama mana yang Anda sukai dari 10 saran di atas?
> 2. **Fitur Prioritas**: Fitur baru mana yang paling penting untuk Anda?
> 3. **Bahasa Prioritas**: Bahasa pemrograman mana yang harus dibuat duluan?
> 4. **Platform Prioritas**: Platform mana yang menjadi fokus utama?

---

## Timeline Estimasi

| Phase | Durasi | Output |
|-------|--------|--------|
| Foundation | 30 menit | README, LICENSE, Structure |
| Core Rules | 1-2 jam | 7 core rule files |
| Language Rules | 2-3 jam | 10+ language files |
| Platform Rules | 1 jam | 6 platform files |
| MCP & Docs | 1 jam | MCP configs, documentation |

**Total Estimasi: 5-7 jam kerja**
