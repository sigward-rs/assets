# Sigward Brand Assets

Official logos and brand artwork for **Sigward** (`sigward-rs`).

## Logo Variants

| Dark Obsidian Avatar | Transparent Mark | Silhouette Mask |
| :---: | :---: | :---: |
| <img src="logo/sigward-logo.jpeg" alt="Sigward Logo — Dark Obsidian" width="240" /> | <img src="logo/sigward-logo-transparent.png" alt="Sigward Logo — Transparent PNG" width="240" /> | <img src="logo/sigward-logo-mask.png" alt="Sigward Logo — Grayscale Mask" width="240" /> |
| [`logo/sigward-logo.jpeg`](logo/sigward-logo.jpeg) | [`logo/sigward-logo-transparent.png`](logo/sigward-logo-transparent.png) | [`logo/sigward-logo-mask.png`](logo/sigward-logo-mask.png) |

## File Reference

| File | Format | Dimensions | Notes |
| --- | --- | --- | --- |
| [`logo/sigward-logo.jpeg`](logo/sigward-logo.jpeg) | JPEG (RGB) | `1024 × 1024` | Primary full-bleed mark on a dark obsidian background. Best for GitHub org/repo avatars, social cards, and dark-themed profiles. |
| [`logo/sigward-logo-transparent.png`](logo/sigward-logo-transparent.png) | PNG (RGBA) | `1024 × 1024` | Full-color brushed-steel and copper shield mark on a transparent background. Best for README headers, docs sites, slides, and app icons. |
| [`logo/sigward-logo-mask.png`](logo/sigward-logo-mask.png) | PNG (8-bit Grayscale) | `1024 × 1024` | High-contrast silhouette mask for alpha compositing, favicons, badges, and monochrome/stencil treatments. |

## Usage Notes

- Prefer `logo/sigward-logo-transparent.png` when embedding the logo in Markdown, documentation, or web pages so it adapts cleanly to surrounding surfaces.
- Use `logo/sigward-logo.jpeg` where a square opaque avatar is expected (e.g., GitHub organization avatar, crates.io/social previews).
- Preserve the `1:1` aspect ratio when scaling; avoid stretching, recoloring the metallic/copper bevels, or cropping into the outer shield border.

### Raw Embed Example

```markdown
<p align="center">
  <img src="https://raw.githubusercontent.com/sigward-rs/assets/main/logo/sigward-logo-transparent.png" alt="Sigward" width="160" />
</p>
```
