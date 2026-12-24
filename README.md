# OIE Web Support Enhanced

Lightweight fork of [gibson9583/oie-web-support-plugin](https://github.com/gibson9583/oie-web-support-plugin) that bundles [azepoyk/oie-web-client-enchanced](https://github.com/azepoyk/oie-web-client-enchanced) instead of the upstream web client.

- Current release line: **1.4.1** (bundles `azepoyk/oie-web-client-enchanced@v1.4.0`)
- Supported OIE versions: **4.5.2, 4.6.0, 4.7.0**
- Artifact: `websupport-<version>.zip` on [Releases](https://github.com/azepoyk/oie-web-support-enchanced-plugin/releases)

## Install

Install `websupport-<version>.zip` via OIE Extensions (or extract it into `extensions/`) and restart OIE. The web administrator is served at `https://<host>:8443/oie-webadmin/`.

## What differs from upstream

- `release.yml` downloads `oie-webadmin.war` from `azepoyk/oie-web-client-enchanced`.
- Upstream SSL.com signing and catalog PR jobs are removed.
- Engine-side APIs (`/api/extensions/websupport/...`) are unchanged.

For full documentation of the plugin APIs and behavior, see [gibson9583/oie-web-support-plugin](https://github.com/gibson9583/oie-web-support-plugin).

## License

[Mozilla Public License 2.0](LICENSE)
