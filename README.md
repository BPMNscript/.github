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

| File                                               | Content                                                                     |
| -------------------------------------------------- | --------------------------------------------------------------------------- |
| `logo-mark-on-light.svg`                           | logo without name for light backgrounds                                     |
| `logo-mark-on-dark.svg`                            | logo without name for the GitHub dark background (#0d1117)                  |
| `logo-mark-mono.svg`                               | logo without name in `currentColor`, renders black through `<img>`          |
| `logo-lockup-on-light.svg`                         | logo with name for light backgrounds                                        |
| `logo-lockup-on-dark.svg`                          | logo with name for the GitHub dark background                               |
| `logo-icon-small.svg`                              | logo without name, drawn for 16 px, light backgrounds only                  |
| `logo-lockup-on-light.png`                         | logo with name for light backgrounds, PNG 128 px high, transparent          |
| `logo-lockup-on-dark.png`                          | logo with name for the GitHub dark background, PNG 128 px high, transparent |
| `logo-mark-on-light.png`                           | logo without name for light backgrounds, PNG 512x512, transparent           |
| `logo-mark-on-dark.png`                            | logo without name for the GitHub dark background, PNG 512x512, transparent  |
| `avatar.svg`, `avatar.png`                         | organization avatar in the blue accent #4263eb, PNG at 512x512              |
| `avatar-black-white.svg`, `avatar-black-white.png` | the same avatar in black and white, PNG at 512x512                          |
| `social/<repo>.svg`, `.png`                        | link preview cards of `bpmnscript`, `validation` and `github`, 1280x640     |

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
