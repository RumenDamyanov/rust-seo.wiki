## Laravel Rust

[Laravel Rust](https://laravel.com/rust) 0.1 already builds the document head with [`with_head`](https://laravel.com/rust/docs/head). Use that for the title, description, and canonical URL that Laravel renders into the layout.

```rust
route.get("/notes", notes::show).with_head(
    laravel::head::Head::new()
        .title("Workshop notes")
        .description("How the bench was leveled."),
);
```

`rumenx-seo` does not depend on Laravel Rust. Use it when you also want Open Graph, Twitter cards, JSON-LD, or the score. Add the beta to the application:

```toml
[dependencies]
rumenx-seo = "0.1.0-beta.1"
```

A handler can append the JSON-LD to a response, or the template can print `document.meta_html()` beside the layout head. Keep one title. If `with_head` already prints the title, do not also print the `<title>` from `meta_html` without removing one of them.

A later adapter can map a `Document` onto `Head`. That mapping is described on the [roadmap](Roadmap). This beta does not ship it, and it does not register a service provider. The [package guide](https://laravel.com/rust/docs/packages) is the shape that adapter would follow: `laravel-rust` with `default-features = false`.
