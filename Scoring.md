## Scoring

`score_document` uses the fields on the document. A complete document can score 100 without HTML:

| Check | Full points |
| --- | --- |
| Title length 30 to 60 characters | 30 |
| Description length 120 to 160 characters | 25 |
| Canonical URL | 15 |
| Image URL | 10 |
| No HTML supplied | 20 |

A title of 10 to 29 or 61 to 70 characters receives 15 points. A description of 50 to 119 or 161 to 220 characters receives 12 points. Lengths outside those bands receive no points for that check. The `notes` list says which checks fell short.

`score_html` replaces the automatic 20 points with two checks of 10:

- The fragment contains exactly one `h1`.
- Every `img` has an `alt` attribute. A fragment with no images passes this check.

```rust
let score = rumenx_seo::score_html(
    &document,
    "<h1>Workshop notes</h1><img alt=\"Bench\" src=\"bench.jpg\">",
);
```

`<h1 class="title">` counts. `<h10>` does not. `<imgimage>` is not an image tag.
