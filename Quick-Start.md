## Quick start

```rust
use rumenx_seo::{score_document, Document};

let mut document = Document::new("Workshop notes").unwrap();
document
    .set_description("How the bench was leveled, with measurements and photographs from the first week of the build.")
    .unwrap()
    .set_canonical("https://example.com/notes")
    .unwrap()
    .set_image("https://example.com/notes.jpg")
    .unwrap()
    .set_site_name("Example")
    .unwrap();

let tags = document.meta_html();
let webpage = document.webpage_json_ld();
let score = score_document(&document);
```

Put `tags` in the document head. Put `webpage` inside `<script type="application/ld+json">`.

`meta_html` includes the title, description, canonical link, robots, Open Graph, and a Twitter card. A page with a publication time uses `og:type` `article`. Otherwise the type is `website`.
