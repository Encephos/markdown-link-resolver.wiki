# Welcome to the markdown-link-resolver Wiki

A lightweight, zero-dependency Python library that resolves relative links and image paths in Markdown documents to absolute URLs.

## Features
- **Zero Dependencies:** Built using Python standard libraries (`re`, `urllib.parse`, `base64`).
- **HTML & Markdown Support:** Resolves standard Markdown links `[text](url)` and embedded HTML tags (`<a href="...">`, `<img src="...">`).
- **Base64 Inlining:** Optionally downloads images and converts them to Base64 strings for direct ingestion into multimodal LLMs (GPT-4o, Claude 3.5).
- **Graceful Fallbacks:** Preserves anchors (`#`), `mailto:` links, absolute URLs, and falls back to text URLs if an image download times out (5-second safety limit).

---

## Installation

Install the package directly via pip:

```bash
pip install markdown-link-resolver
```

---

## Quickstart

```python
from markdown_link_resolver import resolve_markdown_links

base_url = "https://example.com/blog/"
raw_markdown = """
Check our [about us](../about) page.
![Logo](images/logo.png)
<a href="contact.html">Contact Us</a>
"""

# Standard link resolution
resolved = resolve_markdown_links(raw_markdown, base_url)
print(resolved)
```

---

## API Reference

### `resolve_markdown_links(markdown_text: str, base_url: str, inline_images: bool = False) -> str`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `markdown_text` | `str` | *Required* | Raw Markdown string containing relative links or images. |
| `base_url` | `str` | *Required* | Absolute base URL to resolve relative paths against. |
| `inline_images` | `bool` | `False` | When `True`, fetches HTTP(S) images and converts them to `data:image/...;base64` strings. |

---

## Usage Examples

### 1. Preparing Scraped Data for RAG
```python
from markdown_link_resolver import resolve_markdown_links

scraped_md = "Read more [here](/docs/setup.html)."
clean_md = resolve_markdown_links(scraped_md, base_url="https://docs.mysite.com/v1/")
# Output: Read more [here](https://docs.mysite.com/docs/setup.html).
```

### 2. Multi-Modal LLM Pipeline (Base64 Mode)
```python
from markdown_link_resolver import resolve_markdown_links

md_with_image = "![Diagram](https://example.com/assets/arch.png)"
prepared_prompt = resolve_markdown_links(md_with_image, base_url="https://example.com/", inline_images=True)
# Output: ![Diagram](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...)
```
