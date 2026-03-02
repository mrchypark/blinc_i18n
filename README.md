# blinc_i18n

Internationalization package for the Blinc ecosystem.

## Status

This repository was split from `mrchypark/Blinc` (`crates/blinc_i18n`) with history preserved.

## Features

- `Label` and message argument model
- Runtime locale switching
- YAML catalog backend
- Optional Fluent backend via `fluent` feature

## Usage

```toml
[dependencies]
blinc_i18n = { git = "https://github.com/mrchypark/blinc_i18n.git", branch = "main" }
```

## Development

```bash
cargo check
cargo test
```

## License

Apache-2.0
