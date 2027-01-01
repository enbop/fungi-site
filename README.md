# Website

This website is built using [Docusaurus](https://docusaurus.io/), a modern static website generator.

## Installation

```bash
yarn
```

## Local Development

```bash
yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

## Build

```bash
yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

### Analytics

The site uses the official hosted GoatCounter service:

- Dashboard: `https://fungi.goatcounter.com`
- Pageview endpoint: `https://fungi.goatcounter.com/count`
- Script: `https://gc.zgo.at/count.v5.js` (pinned with Subresource Integrity)

GoatCounter filters localhost pageviews by default.

## Deployment

Using SSH:

```bash
USE_SSH=true yarn deploy
```

Not using SSH:

```bash
GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.

## License

Fungi's own website source code and documentation are licensed under the
[Apache License 2.0](LICENSE), except where another license is identified.

This site was created from the
[Docusaurus 3.8.1 starter templates](https://github.com/facebook/docusaurus/tree/fa8ae13e668fcbc0481ce10c0a734e2a5b397293/packages/create-docusaurus/templates).
The retained starter files (including the sample blog, sample images, and
portions of the configuration and page source) retain their original
[MIT license and copyright notice](LICENSES/Docusaurus-MIT.txt).

Visual assets, including images, logos, icons, screenshots, and animations
under `static/img/` and `blog/`, and project names and branding are excluded
from Fungi's Apache-2.0 grant. Any existing third-party licenses and rights
remain in effect; no additional trademark or asset rights are granted here.
Dependencies remain under their respective licenses.
