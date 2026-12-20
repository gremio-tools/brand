<img src="logo/gremio-logo.svg#gh-light-mode-only" alt="Gremio" height="56">
<img src="logo/gremio-logo-dark.svg#gh-dark-mode-only" alt="Gremio" height="56">

# Gremio brand

The single source for Gremio's logo, colours and type. The website, the tools and the READMEs take their visual identity from here, so change it here first.

Open [`index.html`](index.html) in a browser for the style guide.

## What's here

| Path | What it is |
| --- | --- |
| `logo/gremio-logo.svg` | Full logo for light backgrounds |
| `logo/gremio-logo-dark.svg` | Full logo for dark backgrounds |
| `logo/gremio-mark.svg`, `logo/gremio-mark-dark.svg` | The symbol on its own |
| `logo/gremio-wordmark.svg` | The name on its own, without the symbol |
| `logo/gremio-avatar.svg` | Square avatar: the symbol on ink |
| `logo/favicon.svg` | Favicon that follows the browser's light or dark theme |
| `logo/tools/gramil.svg`, `gubia.svg`, `galga.svg` | Tool icons, following the light or dark theme |
| `logo/png/` | PNG exports of the above, for places that don't take SVG |
| `tokens/tokens.css` | Colours, type, spacing and shape as CSS custom properties |
| `index.html` | The style guide |

## Colours

| Name | Hex | Use |
| --- | --- | --- |
| Tinta | `#1E1A17` | Ink: text and the mark |
| Papel | `#F4EEE4` | Paper: backgrounds |
| Almagre | `#D2542A` | Red ochre: the blade, and one main action per view |
| Acero | `#55656F` | Steel: links and secondary detail |
| Boj | `#D9B45B` | Boxwood: planned, highlights |
| Cardenillo | `#35705F` | Verdigris: available, success |

## Type

- **Jost** for headings.
- **IBM Plex Sans** for running text.
- **IBM Plex Mono** for code and commands.

All three are open source and available from Google Fonts.

## Using the tokens

Link `tokens/tokens.css` and build with the role variables (`--bg`, `--text`, `--accent`, `--border`…) rather than the raw colours. The roles switch with the reader's light or dark setting; set `data-theme="light"` or `data-theme="dark"` on the root element to force one.

## Where the brand is used

These repositories hold a copy of some of these files and need updating by hand when the brand changes, until the brand is published as a package:

- [`.github`](https://github.com/gremio-tools/.github): the organization profile
- [`gremio-tools.github.io`](https://github.com/gremio-tools/gremio-tools.github.io): [gremio.tools](https://gremio.tools)

## License

- The design tokens, the style guide and the rest of the code are under the [Apache License 2.0](LICENSE).
- The logo files in `logo/` are under [CC BY 4.0](logo/LICENSE): you can reuse them as long as you credit Gremio.
- Neither license lets you use the Gremio name or logo as your own mark. [TRADEMARKS.md](TRADEMARKS.md) explains what you can and can't do with them.
