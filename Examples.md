## Examples

### Article JSON-LD

An article needs an author and a publication time.

```rust
use chrono::{TimeZone, Utc};

let published = Utc.with_ymd_and_hms(2026, 3, 1, 15, 0, 0).unwrap();
document
    .set_author("Ada")
    .unwrap()
    .set_dates(published, Some(published));
let article = document.article_json_ld().unwrap();
```

Without an author, `article_json_ld` returns `Required("author")`. Without a publication time, it returns `Required("published")`.

### Organization and product

```rust
use rumenx_seo::{Organization, Product};

let mut organization = Organization::new("Example").unwrap();
organization.set_url("https://example.com").unwrap();
let org = document.organization_json_ld(&organization).unwrap();

let mut product = Product::new("Oak bench").unwrap();
product.set_description("A two-meter bench.").unwrap();
let product_json = document.product_json_ld(&product);
```

When the product has no URL or image, the document canonical URL and image are used if they are set.

### Breadcrumbs

```rust
use rumenx_seo::Breadcrumb;

let crumbs = vec![
    Breadcrumb::new("Home", "https://example.com").unwrap(),
    Breadcrumb::new("Notes", "https://example.com/notes").unwrap(),
];
let list = document.breadcrumb_json_ld(&crumbs).unwrap();
```

An empty list is rejected. Each URL must be absolute `http` or `https`.

### Robots

```rust
use rumenx_seo::Robots;

document.set_robots(Robots {
    index: false,
    follow: true,
    archive: false,
});
```

The default is `index, follow`. `archive: false` adds `noarchive`.
