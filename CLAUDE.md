# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Rust client library (`bindist` on crates.io) for the BinDist Customer API. Async, built on `reqwest` with `rustls-tls` (no OpenSSL). MSRV is 1.80, edition 2021.

## Commands

```sh
cargo build --all-targets --locked
cargo clippy --all-targets --locked -- -D warnings   # CI treats warnings as errors
cargo publish --dry-run --locked                     # run before release
cargo run --example list                             # requires BINDIST_API_KEY (BINDIST_BASE_URL optional)
```

There is no test suite yet — `cargo test` exists but has no tests. CI runs build + clippy + publish dry-run only.

`Cargo.toml` sets an extensive `[lints.clippy]` block; treat it as authoritative — adding a lint-suppressing `#[allow]` should be rare and justified.

## Architecture

Four-file `src/` layout:

- `lib.rs` — public re-exports only. The three internal modules (`client`, `error`, `types`) are private; everything external goes through the re-export list. When adding a public type, re-export it here.
- `client.rs` — `Client`, `Page<T>`, and all HTTP methods. Built around one private `request<T, B>` helper that does envelope parsing; individual endpoint methods just build URLs and call it.
- `types.rs` — request options, response DTOs (`Application`, `Version`, `VersionFile`, `DownloadInfo`, `ShareLink`, ...), and internal `Envelope<T>` / `*Data` wrapper structs. Response DTOs use `#[serde(rename_all = "camelCase")]`; the API is camelCase over the wire.
- `error.rs` — `Error` enum and `ApiError` struct. `ApiError` is both the deserialized envelope error and the synthesized error for non-2xx responses that never reached the API's error renderer.

### Envelope + error model (the non-obvious part)

The API wraps successful responses in `{"data": ..., "meta": ..., "error": null}` and failures as `{"error": {"code": "...", "message": "..."}}`. `Client::request` parses the envelope **regardless of HTTP status** so it can surface the structured `error` field even on 4xx/5xx.

When a non-2xx response doesn't parse as our envelope (common for auth middleware, reverse proxies, rate limiters, gateway errors that never reach the API), `synthesize_error` in `client.rs` fabricates an `ApiError`:

- `code` is derived from the HTTP status via `status_code_slug` (`unauthorized`, `forbidden`, `not_found`, `rate_limited`, `server_error`, `http_error`, ...).
- `message` is pulled from a bare `{"message": "..."}` / `{"error": "..."}` body if present, else falls back to the status text.
- `http_status` always holds the underlying code.

Preserve this behavior when touching error handling — callers rely on `ApiError::code` being a stable slug and `http_status` being populated for both kinds of errors.

### Release channels

`Channel` (currently only `Test`) is sent via the `X-Channel` header, not a query param. Endpoints that support it accept it through their options struct (e.g. `ListVersionsOptions::channel`, `GetDownloadInfoOptions::channel`). `Client::send` forwards it. When adding a new channel-aware endpoint, thread the `Option<Channel>` through the options struct rather than adding a separate arg.

### URL building

`Client::url(&["v1", "applications", id])` uses `reqwest::Url::path_segments_mut().extend(...)` so segments are percent-encoded. Never build URLs with `format!` — raw path interpolation of user-supplied ids (application id, version string, token) would miss encoding.
