## Serving the tags

`meta_html` and the JSON-LD methods return strings. The application places them in the page.

```rust
let tags = document.meta_html();
let data = document.webpage_json_ld();
let page = format!(
    "<head>\n{tags}<script type=\"application/ld+json\">{data}</script>\n</head>"
);
```

JSON-LD is JSON text. It does not include the script element, so you can also send it as `application/ld+json` from its own route.

### Axum

Axum is not a dependency of this crate.

```rust
async fn webpage() -> impl axum::response::IntoResponse {
    let body = sample().webpage_json_ld();
    ([("content-type", "application/ld+json; charset=utf-8")], body)
}
```

A Laravel Rust page is on [Laravel Rust](Laravel-Rust).
