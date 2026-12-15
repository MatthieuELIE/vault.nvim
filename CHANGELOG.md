# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Removed

- `VaultArchiveTodos`, `archive_todos()` and its buffer-local `<leader>va`
  keymap (`opts.keys.archive_todos`).

## [0.2.2] - 2026-08-19

### Changed

- Global keymaps are now opt-in via `opts.keys`: omit it and none are set,
  only the `:Vault*` commands are registered. `opts.keys = true` applies the
  previous defaults as-is; a table opts in with per-key overrides.
  Buffer-local keymaps (`toggle_checkbox`, `archive_todos`, active only
  inside vault-managed `todos.md` buffers) remain default-on regardless.

### Fixed

- Warn via `vim.notify` when `templates_path` is configured but the resolved
  template file is unreadable, instead of silently seeding an empty note.

## [0.2.1] - 2026-07-27

### Fixed

- `quick_add_todo` now routes through the same open-buffer path as the other
  toggles, and reports save/write errors via `vim.notify` instead of failing
  silently.

## [0.2.0] - 2026-07-13

### Added

- Quick add a todo via prompt, without opening the buffer (`VaultQuickAddTodo`).
- Archive checked todos out of `todos.md` into `archive.md` (`VaultArchiveTodos`).
- `todo_count()` for statusline integration (lualine/heirline), returning the
  number of unchecked todos in the current project's `todos.md`.

### Changed

- Replaced `VaultSearchTodos` with a scoped, vault-wide `VaultSearch` covering
  todos, daily notes, or the whole vault.

### Fixed

- Stale fzf-lua mention in the search architecture docs.

## [0.1.0] - 2026-07-09

### Added

- Project-specific TODO list toggle (`VaultToggleTodo`), namespaced per git project root.
- Checkbox toggler (`VaultToggleCheckbox`) for todo lines.
- Daily diary note toggle (`VaultToggleDiary`), with previous/next day navigation
  (`VaultDiaryNext`/`VaultDiaryPrev`) and jump-to-date (`VaultDiaryGoto`).
- Cross-project todo search (`VaultSearchTodos`), using Telescope or fzf-lua if
  installed, falling back to the quickfix list.
- Configurable templates for todos and daily notes.
- Configurable diary filename date format.

### Fixed

- `split = 'edit'` toggle-off when it is the last window.
- Only one diary note open at a time, even when mixing direct toggle and navigation.
- Hardened path resolution, project root detection, and directory creation.

### Changed

- Split `init.lua` into `config`/`buffer`/`notes`/`init` modules.
