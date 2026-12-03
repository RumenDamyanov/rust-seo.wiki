## Roadmap

This beta is the part that can be built without a network call or a framework. Later betas can add the rest of what [php-seo](https://github.com/RumenDamyanov/php-seo) and [npm-seo](https://github.com/RumenDamyanov/npm-seo) do. Those packages will stay the reference for behavior. This crate will not pretend to match them until the feature exists.

### AI generation

The PHP and TypeScript packages can ask a provider for a title, a description, or image alt text. A later beta can accept a provider trait and return text for the same `Document` fields. The providers themselves, API keys, and model names stay outside this crate's default build. No provider ships in 0.1.0-beta.1.

### Richer HTML checks

The current HTML score counts one `h1` and image `alt` text. Later checks can look at heading order, link text, and the length of the visible copy. They should stay deterministic and local.

### Caching and rate limits

The other SEO packages cache generated text and limit provider calls. That belongs with the AI work, because this beta does not call a provider. A cache would sit in front of a provider, not in front of `meta_html`.

### Framework adapters

Express, Next.js, Fastify, Laravel, and Symfony adapters exist for the other languages. This crate stays a library. An adapter would be a separate crate that depends on the framework with its default features off.

### Laravel Rust head tags

Laravel Rust 0.1 already renders titles, descriptions, and canonical links with `with_head`. A later beta can offer a function that copies a `Document` into a `laravel::head::Head`. That function would live in an adapter crate that depends on `laravel-rust`, not in `rumenx-seo` itself. Until then, the application sets `with_head` and can still print `meta_html` or JSON-LD where it wants the extra tags.

### What will stay

URL checks, escaped output, and the rule that a missing required field returns `Error` without changing the value. Those match the other Rust crates in this set.
