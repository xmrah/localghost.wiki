
---

### 3. Sayfa: Environment & Features
*Yeni sayfa oluştur → Başlık: `Environment & Features` → İçerik:*

```markdown
# Environment & Features (v0.8+)

LocalGhost is context-aware. It adapts to your specific system configuration.

## 1. Environment Profiling (`--env`)

LocalGhost automatically detects installed tools and aliases to generate the most efficient commands for **your** system.

- **Shell Detection:** Identifies if you are running `bash`, `zsh`, or `fish`.
- **Tool Replacement:**
  - `find` → `fd`
  - [ls](cci:1://file:///home/xmrah/Projects/ghost/localghost.py:276:0-286:51) → `eza`
  - `grep` → `rg` (ripgrep)
  - `cat` → `bat`
- **Hardware Context:** Detects GPU vendor (NVIDIA/AMD/Intel) to suggest correct monitoring tools (`nvidia-smi` vs `radeontop`).

> **Note:** The profile is cached in `~/.local/share/localghost/env.json` for 24 hours. Run `localghost --refresh-env` to update immediately.

## 2. Command History (`--history`)

LocalGhost keeps a local history of your queries to provide context for follow-up questions.

- **Storage:** `~/.local/share/localghost/history.json`
- **Retention (TTL):** Default 7 days. Configurable via `LOCALGHOST_HISTORY_TTL`.
- **Privacy:** Stored locally. Never uploaded.
- **Clear History:** `localghost --clear-history`

## CLI Options

| Flag | Description |
|---|---|
| `--help` | Show usage help |
| `--version` | Show version |
| `--models` | List available Ollama models |
| `--env` | Show detected environment profile |
| `--history` | Show recent command history |