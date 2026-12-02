# Leyline Rust SDK (`leylinedb`)

Official asynchronous Rust client for the [Leyline](https://leylinedb.com) serverless graph database API.
Requires Rust 1.88+ (Edition 2024) and Tokio.

## Install

```toml
[dependencies]
leylinedb = "0.1"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

## Quickstart

Set `LEYLINE_API_KEY` to a service-account credential with graph read access and `LEYLINE_ORGANIZATION_ID` to your organization identifier:

```rust,no_run
use leylinedb::{Config, LeylineClient, ListGraphsInput, Token};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = LeylineClient::new(
        Config::new("https://api.leylinedb.com")
            .token(Token::fixed(std::env::var("LEYLINE_API_KEY")?)),
    );
    let input = ListGraphsInput::builder()
        .organization_id(std::env::var("LEYLINE_ORGANIZATION_ID")?)
        .build()?;
    let page = client.list_graphs(input).await?;
    println!("{} graphs on this page", page.graphs.len());
    Ok(())
}
```

The client automatically attaches `x-amz-content-sha256` and `Leyline-Version` headers on every request.

## Builders, clearable fields, pagination, and retries

- **Builders & clearable fields:** Each operation takes an `Input::builder()`. On update operations that declare clearable optional fields, call `.clear_<field>()` to serialize explicit JSON `null`, or omit it to leave the value unchanged.
- **Pagination:** Use `client.<operation>_pages(input)` to stream pages lazily until `next_token` is absent.
- **Idempotency & retries:** Omitted `client_token` values are generated once per call and reused across retries, including throttling, transient `5xx`, and retryable `409 ConflictException` reasons (`concurrentModification`, `writeOutcomeUnknown`). Configure retry policy via `Config::retry`.
- **Errors:** Operations return `Error<E>`, exposing typed modeled service errors (`Error::Service`) and HTTP metadata (`Error::metadata()`).

## Documentation

- [SDK guides (`docs/`)](./docs/README.md)
- [API docs on docs.rs](https://docs.rs/leylinedb)
- [Full Leyline documentation & API reference](https://leylinedb.com/docs/)
- [Rust SDK reference](https://leylinedb.com/docs/sdk/rust/)

## License

[Apache-2.0](./LICENSE)
