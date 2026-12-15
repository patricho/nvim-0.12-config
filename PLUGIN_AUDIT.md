# Plugin Security Audit

Audit date: 2026-05-28
Scope: All plugins under `data/nvim12/site/pack/core/opt/`
Methodology: Manual source code review of all Lua/Vimscript runtime files for network calls, shell execution, file I/O, dynamic code evaluation, and obfuscated behavior.

## Trusted (not audited in detail)

- **mini.\*** — Popular, well-established plugin suite by echasnovski.
- **flash.nvim** — Widely used, authored by folke.
- **snacks.nvim** — Widely used, authored by folke.
- **nvim-treesitter** — Official Neovim tree-sitter integration.

## Audited Plugins

### bufferline.nvim
Clean. Renders a tabline in the Neovim statusline area. Zero network requests, no shell commands at runtime, no file I/O. All `vim.cmd` calls use hardcoded commands or numeric-only buffer/tab IDs. No dynamic code evaluation. Does exactly what it advertises: display and manage buffer tabs.

### conform.nvim
Clean. Runs external formatter tools (`prettier`, `black`, etc.) via `vim.system` — this is its core purpose. No network requests, no `loadstring`/`dofile`/eval. Formatter commands are user-configured; the plugin simply orchestrates their execution. Writes temp files during formatting (cleaned up after) and a log file in Neovim's stdpath. No hidden behavior.

### diffview.nvim
Clean. Spawns `git`/`hg` processes via `vim.loop.spawn` with argument arrays (no shell interpretation, no shell injection). No network requests. Temp files are created and cleaned up for staging operations. Uses `fnameescape` for file paths. The `luaeval` call is hardcoded — passes data, not code. No surprises.

### dropbar.nvim
Clean. Winbar breadcrumb navigation. Two `vim.system` calls for file preview (`ls`, `file`) — always on the current buffer's file path. No network, no file writes. No `loadstring`/`dofile`. The `configs.eval` helper only invokes user-config-provided functions. Clean.

### fzf-lua
Clean. Wraps the `fzf` CLI fuzzy finder — shell execution is inherent. Uses `loadstring` in several places, but all operate on the user's own configuration or internal plugin data (function serialization for multiprocess IPC). The colorscheme loader executes Lua from a bundled list (supply-chain risk if the plugin itself is compromised, but no hidden behavior). No network requests from runtime code. All behavior serves the advertised purpose: fuzzy finding across files, buffers, git, LSP, etc.

### gitlinker.nvim
Clean. Constructs permalink URLs from git remote data and copies them to clipboard / opens browser. Runs `git` commands via `plenary.job` (argument arrays, no shell). No network requests — URLs are constructed purely via string concatenation from local git data. One minor code quality note: `actions.lua:10` uses string interpolation into `nvim_command` for clipboard copy, which is theoretically injectable if a git remote URL contained a single quote, but no evidence of exploitation or hidden behavior. The plugin does exactly what it claims: generate git permalinks.

### gitsigns.nvim
Clean. The de facto standard git integration plugin for Neovim. Runs `git` commands via `vim.system` with argument arrays. Optionally invokes the `gh` CLI for PR blame annotations (opt-in feature). Reads git repository metadata files (`.git/HEAD`, `packed-refs`). Uses `string.dump` + `loadstring` for diff computation in worker threads — only on its own internal functions, not external data. No network calls. No hidden behavior.

### lspkind.nvim
Clean. A pure data-mapping: maps LSP completion kind IDs to icon strings. 260 lines, zero I/O, zero network, zero shell commands, zero eval. The only plugin in the set with no `require` statements at all. Harmless.

### lualine.nvim
Clean. Statusline/tabline/winbar plugin. Runs `git diff` via `vim.fn.jobstart` to show diff stats in the statusline. Reads `.git/HEAD` for branch name. The `eval_func_component.lua` uses `loadstring` to evaluate user-provided Lua expressions — this is an intentional feature for power users writing inline expressions in their config, not hidden behavior. Theme files are loaded via `dofile` from the Neovim runtime path with filename validation. No network access. No surprises.

### nvim-notify
Clean. Replaces `vim.notify()` with animated notification popups. Zero network, zero shell commands, zero file I/O in runtime code. Dynamic `require` for render/stage modules uses strings from user config only (trusted input). All rendered output goes into Neovim buffers and windows. Clean and contained.

### nvim-web-devicons
Clean. A static lookup table mapping file extensions to icon glyphs and hex colors. No network, no shell, no file I/O, no eval in runtime code. The `:NvimWebDeviconsHiTest` command runs `highlight` commands with icon-derived group names — user-invoked diagnostic tool. Build scripts under `scripts/` are development-only. Harmless.

### plenary.nvim
Clean. General-purpose utility library used by many other plugins. Provides `plenary.job` (process spawning via `uv.spawn`), `plenary.curl` (wraps `curl` binary), `plenary.path` (filesystem operations via `uv.fs_*`). All I/O is explicit — the library provides tools, doesn't use them autonomously. The test harness (`test_harness.lua`) uses `loadstring` on command arguments and `dofile` on test files — this is developer tooling. No hidden network requests or data collection.

### satellite.nvim
Clean. Scrollbar decorations in floating windows. No network, no shell commands, no file I/O. Operates entirely within Neovim's Lua API (buffers, windows, extmarks). Dynamic `require` iterates over hardcoded handler names only. Clean.

### todo-comments.nvim
Clean. Highlights and searches TODO-like comments using Treesitter. The only external process is `rg` (ripgrep) via `plenary.job` with hardcoded arguments and no shell. The `cwd` parameter is sanitized with `fnamemodify`, and keyword filters are checked against a predefined whitelist. No eval, no network, no file writes. Clean.

### token
Clean. Colorscheme by ThorstenRhau. Pure highlight group definitions with a compilation cache feature. The `compile.lua` uses `load` on self-generated Lua code (during `:TokenCompile`) and `loadfile` on its own cache files under `stdpath('cache')/token/`. No network, no shell commands at runtime. No hidden behavior.

### vague.nvim
Clean. Colorscheme by Alberto Hernandez (~400 lines of highlight group definitions). Zero network, zero shell, zero file I/O, zero eval. The `setup()` function merges user config tables — purely declarative. Harmless.

### vim-easy-align
Clean. Text alignment plugin by Junegunn Choi. Pure Vimscript, no Lua. Operates on in-memory buffer lines via `getline()`/`setline()`. Uses `eval()` on user-supplied `:EasyAlign` option strings (command argument parsing) and `luaeval()` for Treesitter highlight detection — both are standard Vim plugin patterns, not hidden behavior. No network, no shell commands, no file I/O.

### which-key.nvim
Clean. Keymap discovery popup by folke. Zero network, zero shell commands in runtime code. One debug log file write (`./wk.log`) — opt-in via `Config.debug = true`. Reads Neovim's internal keymap/register/mark/spelling APIs. No eval, no dynamic code loading. The `tests/minit.lua` test bootstrap fetches lazy.nvim via curl, but this is test infrastructure, not shipped code. Clean.

## Summary

All 18 audited plugins are safe. None contain:
- Hidden network calls, telemetry, or data exfiltration
- Obfuscated or misleading code
- Backdoors or unauthorized behavior
- Functionality beyond their advertised purpose

External operations (shell commands, file I/O, dynamic code evaluation) are all legitimate and directly serve each plugin's stated functionality. No plugin exhibits malicious characteristics.
