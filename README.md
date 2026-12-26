# Opale Dark Redmine Theme

A dark version of the [Opale](https://github.com/gagnieray/opale) theme for Redmine 6.x & 7.x.

[![AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Linters](https://github.com/muzsij/opale-dark/actions/workflows/lint.yml/badge.svg)](https://github.com/muzsij/opale-dark/actions/workflows/lint.yml)
[![SCSS](https://img.shields.io/badge/SCSS%20code%20style-Standard-brightgreen.svg)](https://github.com/stylelint-scss/stylelint-config-standard-scss)
[![CSS](https://img.shields.io/badge/CSS%20code%20style-SMACSS-brightgreen.svg)](https://github.com/cahamilton/stylelint-config-property-sort-order-smacss)

---

![Issues list](./screenshots/issues.png)

![Issue with a code block](./screenshots/issue.png)

## Main features

* Dark navy color scheme,
* Readable source code, with syntax highlighting made for dark backgrounds,
* Left sidebar,
* Colored trackers links,
* Jira-inspired priority icons,
* Customizable with SCSS.

## Differences from Opale

This fork follows the `master` branch of Opale. It currently includes all upstream changes up to November 14, 2026 (1.7.2 and later fixes).

It is a standalone dark theme: it does not switch between light and dark, and it does not follow the dark mode setting of the operating system.

| Area | Opale | Opale Dark |
| --- | --- | --- |
| Page and panels | White and light grey | Dark navy (`#1a1a2e`, `#16213e`) with blue borders (`#0f3460`) |
| Brand color | `#628db6` | `#003870` |
| Code blocks | Light syntax highlighting palette | Dark palette inspired by GitHub, on a `#0d1b2a` background |
| Commonmark alerts | Darkened titles | Lightened titles |
| Calendar | Pale yellow issue cards | Dark issue cards |
| Projects list | Equal columns, one for each top-level project | Compact cards, project groups with several levels in full width and in columns |
| Editor toolbar | Dark icons | Inverted, light icons |
| Select2 fields, Agile boards | Light | Dark |
| Redmine Backlogs plugin | Supported | **Not supported**, its styles have been removed |
| Redmine 5.x | Supported by a separate branch | **Not supported** |

Most of the colors are defined as variables in [`src/sass/_variables.scss`](./src/sass/_variables.scss), including new ones for code blocks (`$code-*`) and syntax highlighting (`$syntax-*`).

If you are looking for the light theme, use the original [Opale](https://github.com/gagnieray/opale).

## Install

The compiled stylesheets are part of this repository, so there is nothing to build.

1. Clone this repository into your Redmine's `themes` folder:

   ```bash
   git clone https://github.com/muzsij/opale-dark.git themes/opale-dark
   ```

   or [download the `master` branch](https://github.com/muzsij/opale-dark/archive/refs/heads/master.zip), and decompress the archive there,
2. restart Redmine,
3. go to `Redmine > Administration > Settings > Display`, select the theme from the list and save the settings.

To update the theme, run `git pull` in its folder, then restart Redmine.

## Customize

Change the variables in `src/sass/_variables.scss`, then rebuild the stylesheets:

```bash
npm install
npm run build
```

## Troubleshooting

**Upon initial installation, it might occur that the theme appears to be broken because the assets were not loaded**.

This happens because the assets of the theme have not been precompiled properly by Redmine.

Usually simply restarting the server should fix that.

If not, run the command `bundle exec rake assets:precompile RAILS_ENV=production` before restarting the server.

If deploying to a sub-uri, set the relative URL root as follows: `bundle exec rake assets:precompile RAILS_ENV=production RAILS_RELATIVE_URL_ROOT=/sub-uri`.

If you still experience issues with missing assets in the browser, try removing the public/assets directory before re-running the precompile: `bundle exec rake assets:clobber RAILS_ENV=production`.

## Contributing

[Pull requests](https://github.com/muzsij/opale-dark/pulls) about the dark theme are welcome.

If the problem also exists in the light theme, please report it to [Opale](https://github.com/gagnieray/opale/issues) instead.

## Authors

Opale is made by [Guillaume AGNIERAY](https://github.com/gagnieray) and its contributors: [read more about the authors](./AUTHORS.md).

The dark version is maintained by [muzsij](https://github.com/muzsij).

## Copying

_Opale Redmine Theme_ is licensed under the [GNU Affero General Public License v3.0 or later](https://www.gnu.org/licenses/agpl-3.0), the text of which can be found in [LICENSE](./LICENSE).

Licensing of included components:

* Normalize.css : [MIT License](https://github.com/necolas/normalize.css/blob/master/LICENSE.md),
* Bootstrap Mixins : [MIT License](https://github.com/twbs/bootstrap/blob/main/LICENSE),
* Tabler Icons: [MIT License](https://github.com/tabler/tabler-icons/blob/main/LICENSE).

All unmodified files from these projects retain their original copyright and license notices: see the relevant individual source files in `src/sass/vendor/`
