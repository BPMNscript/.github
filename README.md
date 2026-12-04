<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-dark.svg">
  <img alt="BPMNscript" src="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-light.svg" height="64">
</picture>

# BPMNscript/.github

Files shared by every repository of the [BPMNscript organization](https://github.com/BPMNscript):

- [`profile/README.md`](profile/README.md), the organization profile page.
- [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) and the issue and pull request templates in [`.github/`](.github/), the defaults for every repository without its own.
- The logo in `assets/`.

## Logo

Every README embeds the logo from `assets/`, and the VS Code extension icons and the browser editor's `brand.ts` derive from it.
The lockup wordmark is outlined as paths, since github.com shows SVG images without their fonts.

| File                        | Content                                                              |
| --------------------------- | -------------------------------------------------------------------- |
| `logo-mark-on-light.svg`    | mark for light backgrounds                                           |
| `logo-mark-on-dark.svg`     | mark for the GitHub dark background (#0d1117)                        |
| `logo-mark-mono.svg`        | mark in `currentColor`, renders black through `<img>`                |
| `logo-lockup-on-light.svg`  | mark and wordmark for light backgrounds                              |
| `logo-lockup-on-dark.svg`   | mark and wordmark for the GitHub dark background                     |
| `logo-icon-small.svg`       | mark drawn for 16 px, light backgrounds only                         |
| `avatar.svg`, `avatar.png`  | organization avatar, PNG at 512x512                                  |
| `social/<repo>.svg`, `.png` | social previews of `bpmnscript`, `validation` and `github`, 1280x640 |

Embed the logo by raw URL in a `<picture>`, and GitHub picks the file for the reader's theme:

<!-- prettier-ignore -->
```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-dark.svg">
  <img alt="BPMNscript" src="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-light.svg" height="64">
</picture>
```

## License

The contents of this repository are licensed under the [Apache License 2.0](LICENSE).
