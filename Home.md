## rumenx-seo

`rumenx-seo` builds meta tags, Open Graph tags, Twitter cards, and JSON-LD from values you already have. It also scores those fields. It does not call an AI provider.

This is beta `0.1.0-beta.1`. The [roadmap](Roadmap) lists what later betas can add.

Repository: [RumenDamyanov/rust-seo](https://github.com/RumenDamyanov/rust-seo)

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Examples](Examples)
- [Scoring](Scoring)
- [Roadmap](Roadmap)
- [Serving the tags](Serving)
- [Laravel Rust](Laravel-Rust)
- [Development](Development)

### How this crate differs

- Titles and descriptions are the strings you pass. [php-seo](https://github.com/RumenDamyanov/php-seo) and [npm-seo](https://github.com/RumenDamyanov/npm-seo) can also ask an AI provider to write them.
- The score is a fixed set of checks. It does not rank a page with a model.
- There is no framework adapter. Laravel Rust already has `with_head` for page titles. This crate does not replace it.

The other Rust crates are [rust-sitemap](https://github.com/RumenDamyanov/rust-sitemap), [rust-feed](https://github.com/RumenDamyanov/rust-feed), [rust-calendar](https://github.com/RumenDamyanov/rust-calendar), and [rust-vcard](https://github.com/RumenDamyanov/rust-vcard). Each has its own API.
