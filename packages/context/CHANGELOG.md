# Changelog

## [Unreleased]

## [0.3.0] - 2026-11-30

### Changed

- Update dependencies and set the minimum supported versions to Pi 1.7.0 and Node.js 22.19.0.

### Fixed

- Include skills exposed through Bash, the final project instructions file, and per-tool rules in the context breakdown.
- Report the compaction reserve for the current model, including model-specific overrides.

## [0.2.3] - 2026-08-03

### Changed

- Add a package gallery image showing the context report.

## [0.2.2] - 2026-07-28

### Changed

- Use the dim color for the compaction reserve in the context graph and breakdown.

## [0.2.1] - 2026-07-26

### Changed

- Update Pi development dependencies to 0.82.1.

## [0.2.0] - 2026-07-16

### Changed

- Make the usage graph responsive to the available rows and columns, with a dynamic per-block token scale and at least one block for every non-zero category.
- Restyle the estimated breakdown with highlighted token values, muted percentages, and color-coded category markers.
- Use filled circles for most graph categories, a fisheye for conversation, and an outlined circle for free space.
- Move the keyboard controls into the bold report border and make the top content padding scroll away with the report.
- Refresh the README screenshot and responsive-graph verification guidance.

### Fixed

- Preserve complete breakdown values in side-by-side layouts by sizing the graph against the rendered summary width.

## [0.1.0] - 2026-07-09

### Added

- Add the `/context` command with an inline, scrollable context-usage report.
- Show prompt composition and token sizing for the active session.
- Show the configured auto-compaction reserve in the context graph and breakdown.
- Show the number of compactions on the current conversation branch.

### Fixed

- Attribute tool definitions, prompt snippets, and prompt guidelines to their tools without double-counting them in the system prompt.
- Include prompt wrappers and resource paths in memory-file and skill estimates.
- Show unknown context capacity accurately after compaction.
- Build reports from the current session and prompt configuration.
- Avoid opening terminal-only UI in non-TUI modes.
- Report active tool tokens consistently across summaries and details.

### Changed

- Add `u` and `d` aliases for paging through the context report.
- Simplify tool detail lines and remove the report capture-age line.
- Align development dependencies with Pi 0.80 and remove the unused `typebox` peer.

[Unreleased]: https://github.com/Chase-C/pi9/compare/context-v0.3.0...HEAD
[0.3.0]: https://github.com/Chase-C/pi9/compare/context-v0.2.3...context-v0.3.0
[0.2.3]: https://github.com/Chase-C/pi9/compare/context-v0.2.2...context-v0.2.3
[0.2.2]: https://github.com/Chase-C/pi9/compare/context-v0.2.1...context-v0.2.2
[0.2.1]: https://github.com/Chase-C/pi9/compare/context-v0.2.0...context-v0.2.1
[0.2.0]: https://github.com/Chase-C/pi9/compare/context-v0.1.0...context-v0.2.0
[0.1.0]: https://github.com/Chase-C/pi9/releases/tag/context-v0.1.0
