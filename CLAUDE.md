# CLAUDE.md — filament-event-sourcing-demo

A demonstration Filament application that integrates the
[albertoarena/filament-event-sourcing](https://github.com/albertoarena/filament-event-sourcing)
package, used to test the package end to end and capture screenshots for its docs and a blog post.

## Git Commit Conventions

### Format

- type: short subject line (max 50 chars)
- Detailed body paragraph explaining what and why (not how).

### Rules

- No Claude attribution - NEVER include "Generated with Claude Code" or "Co-Authored-By: Claude"
- Keep first line under 50 characters
- Use heredoc for multi-line commit messages

## Dependencies

- `config.platform.php` in composer.json pins the lock file to the lowest
  supported PHP. When the PHP floor in `require.php` moves, raise
  `config.platform.php` to match.
