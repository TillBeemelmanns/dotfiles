# Dotfiles

### Auto-installed to `~/.local/bin`
`./install` downloads these automatically if missing (Linux + macOS, skips if already installed):
- yazi
- bat
- delta
- lazygit
- shw (images / videos / markdown viewer)
- turm (Linux only)

### Install manually
- zsh
- [Claude Code](https://claude.com/product/claude-code) (auto-updates): `curl -fsSL https://claude.ai/install.sh | bash`
- [Codex CLI](https://github.com/openai/codex): `curl -fsSL https://chatgpt.com/codex/install.sh | sh`

### Install on host
- ghostty

### Install dotfiles
```bash
git clone https://github.com/TillBeemelmanns/dotfiles
cd dotfiles
git submodule init
git submodule update
./install
```
