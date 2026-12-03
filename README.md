<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-dark.svg">
  <img alt="BPMNscript" src="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-light.svg" height="64">
</picture>

# BPMNscript/.github

This repository holds what every repository of the [BPMNscript organization](https://github.com/BPMNscript) shares:

- [`profile/README.md`](profile/README.md), the page shown on the organization profile.
- The default community files, [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), which apply to every repository without its own.
- The default issue templates and pull request template in [`.github/`](.github/).
  A repository with its own `.github/ISSUE_TEMPLATE/` directory gets none of the issue templates from here.
- The logo files in `assets/`.

## Logo

The files in `assets/` are the source of the logo.
The READMEs of all repositories embed them from here, and the VS Code extension icons and the browser editor's `brand.ts` are derived from them.
The mark is monochrome, so the mark and the lockup each come in a version for light and for dark backgrounds.
The wordmark in the lockups is outlined as paths, because an SVG embedded as an image on github.com cannot load fonts.

| File                            | Content                                                                                                                     |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `logo-mark-on-light.svg`        | mark for white backgrounds                                                                                                  |
| `logo-mark-on-dark.svg`         | mark for the GitHub dark background (#0d1117)                                                                               |
| `logo-mark-mono.svg`            | mark in `currentColor`, which follows the surrounding text colour when the SVG is inlined and renders black through `<img>` |
| `logo-lockup-on-light.svg`      | mark and "BPMNscript" wordmark for white backgrounds                                                                        |
| `logo-lockup-on-dark.svg`       | mark and wordmark for the GitHub dark background                                                                            |
| `logo-icon-small.svg`           | mark drawn for 16 px in #1f2328, for light backgrounds only                                                                 |
| `avatar.svg`, `avatar.png`      | square organization avatar, PNG at 512x512                                                                                  |
| `social/bpmnscript.svg`, `.png` | social preview of `bpmnscript`, 1280x640                                                                                    |
| `social/validation.svg`, `.png` | social preview of `validation`, 1280x640                                                                                    |
| `social/github.svg`, `.png`     | social preview of this repository, 1280x640                                                                                 |

To show the logo at the top of a README, embed it by its raw URL with a `<picture>` element.
GitHub then picks the light or dark file from the reader's theme setting:

<!-- prettier-ignore -->
```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-dark.svg">
  <img alt="BPMNscript" src="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-light.svg" height="64">
</picture>
```

## License

The contents of this repository are licensed under the [Apache License 2.0](LICENSE).
