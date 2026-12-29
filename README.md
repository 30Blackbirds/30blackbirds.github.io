# 30blackbirds.github.io

Sends visitors from the old documentation addresses to the new ones.

| Old | New |
| --- | --- |
| `/vitepress-plugin-color-preview/` | [`/markdown-swatches/`](https://30blackbirds.github.io/markdown-swatches/) |
| `/vitepress-plugin-diagram/` | [`/static-mermaid/`](https://30blackbirds.github.io/static-mermaid/) |

- The front pages have a small page of their own in a folder with the old name.
- Every other address under an old name goes through `404.html`, which keeps the rest of the path.

The documentation itself is in [markdown-swatches](https://github.com/30Blackbirds/markdown-swatches) and [static-mermaid](https://github.com/30Blackbirds/static-mermaid). GitHub Pages publishes this repository from `main`.
