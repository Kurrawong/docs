# Upgrading Prez

How Prez is upgraded depends on how it is deployed: by changing the image tag for a [container image](#container-image) deployment, or by bumping the Prez version and relocking for an [Azure Functions](#azure-functions) deployment. This page lists the available versions, the security fixes in each, and what changes when upgrading from an earlier version.

## Images and Versioning

- **The Prez API** is published as `ghcr.io/rdflib/prez:<version>`, one image per release.
- **The Prez UI packages** (`prez-ui`, `prez-lib`, `prez-components`) are published on npm and released together. Their version numbers are independent of the API's.
- **System and Python packages** in the image are installed when it is built, so each release also picks up newer packages.

### Tested Compatible Versions

| Version | Image | Compatible with | 
| --- | --- | --- |
| 4.25.2 | `ghcr.io/rdflib/prez:4.25.2` | Prez UI 4.1.4, 4.3.0; Fuseki 5.6.0-1, 6.2.0-1 |
| 4.14.2 | `ghcr.io/rdflib/prez:4.14.2` | Prez UI 4.1.3, 4.3.0; Fuseki 5.6.0-1, 6.2.0-1 |
| 4.9.3 | `ghcr.io/rdflib/prez:4.9.3` | Prez UI 4.1.3; Fuseki 5.6.0-1 |

### Security fixes

| Version | Package | Issue | Fixed version |
| --- | --- | --- | --- |
| 4.25.2 | certifi | [eMudhra emSign CA certificate incident](https://discuss.python.org/t/information-for-python-users-regarding-emudhra-emsign-ca-certificate-security-incident/109576) | 2026.10.19 |
| 4.25.2 | pip | [eMudhra emSign CA certificate incident](https://discuss.python.org/t/information-for-python-users-regarding-emudhra-emsign-ca-certificate-security-incident/109576) | 26.2.2 |

## Upgrade steps

1. Read the [things to check](#things-to-check-when-upgrading) for every version between the current one and the target.
2. Update custom themes first if an entry requires it (see [Custom themes](#custom-themes)).
3. Upgrade the Prez API for your deployment method (below).
4. Restart Prez after any data or config load, because Prez reads endpoints, profiles and prefixes at startup.

### Container image

For [container image](deploying/container-image.md) deployments, on any host.

Change the Prez API image tag to the target version, then redeploy. Package versions inside the image are fixed by that release.

### Azure Functions

For [Azure Functions](deploying/azure-functions.md) deployments. The steps depend on where the Prez code comes from.

**From the Prez repository:** check out the target release tag and republish with `azure/publish_or_start.sh`. Package versions are fixed by that release's lockfile, as with the container image.

**From your own project:** your project's lockfile decides every package version, not the Prez release, so security fixes in dependencies can be applied without waiting for a new Prez release.

1. In `pyproject.toml`, change the Prez `rev` to the target tag (e.g. `v4.25.3`).
2. To require a fixed version of a dependency, add a minimum version under `[tool.uv]`:
    ```toml
    [tool.uv]
    constraint-dependencies = ["anyio>=4.14"]
    ```
3. Relock to the newest versions allowed by Prez's version ranges and your constraints: `uv lock --upgrade` (or `uv lock --upgrade-package <name>` for specific packages).
4. If using a bundled pyoxigraph store, keep the `oxigraph` CLI on the same minor version as Prez's `pyoxigraph` (shown in `uv.lock`), and rebuild the store. Stores built with one minor version may not open in another.
5. Check for known vulnerabilities, e.g. `uvx pip-audit -r requirements.txt` after exporting, then redeploy.

The examples use uv, but any tool with a lockfile works.

## Things to check when upgrading

Not a full list of changes: only what may need action or will look different after upgrading, newest first. Each entry applies when upgrading to that version from an earlier one. Full release notes are on [GitHub](https://github.com/RDFLib/prez/releases).

**4.25**

- **Requires Prez UI 4.1.4 or later.** Responses now label datatypes (`xsd:string prez:label "string"`), and item pages crash in themes on 4.1.3 or older.
- **Lists and concept hierarchies are no longer alphabetical.** Since 4.15.0, responses are written with pyoxigraph, which doesn't keep the sorted order.
- **`POST /cql`** requires a `{"filter": …}` body and `Content-Type: application/json`. This only affects clients that call the API directly; the Prez UI doesn't use it.

**4.14 (From 4.9.3)**

- **Built-in vann prefixes were removed,** so generated CURIEs in URLs can change.
- **Prez's own dropdown JSON-LD and CSV output was removed.** This only affects sites that used these downloads; the theme has to produce them instead.

## Custom themes

Themes are built on the Prez UI packages. This section covers upgrading them; deploying Prez UI isn't covered in these docs yet (see [Prez UI](ui.md)). When an upgrade requires a newer Prez UI:

- Keep `prez-ui`, `prez-lib` and `prez-components` on the same version, pinned exactly (for example `"4.1.4"`), so a later `pnpm update` can't move to an incompatible version.
- On Prez UI 4.1.x (Nuxt 3), use a `~` range or exact pin. A `^` range allows 4.3.x, which uses Nuxt 4, Tailwind 4 and reka-ui, and breaks themes built for 4.1.x.
- On Prez UI 4.1.x (Nuxt 3), replace `"vue": "latest"` and `"vue-router": "latest"` (from the `create-prez-app` template) with version ranges, and add pnpm overrides `"vue": "$vue"` and `"vue-router": "$vue-router"`. Otherwise regenerating the lockfile pulls in vue-router 5, which Nuxt 3 doesn't use.

### Updating theme dependencies

`package.json` ranges set which versions are allowed, `pnpm.overrides` set minimum versions for packages your dependencies pull in, and `pnpm-lock.yaml` records the exact versions installed.

1. Add an override for each flagged package, e.g. `"pnpm": { "overrides": { "simple-git": ">=3.32.0" } }`. `pnpm audit --fix` adds these for you.
2. Run `pnpm update` to move everything to the newest versions within those ranges. `pnpm install` alone keeps the existing lockfile, and `pnpm update --latest` ignores the ranges, so avoid both for upgrades.
3. Check with `pnpm audit --prod`, then commit `package.json` and `pnpm-lock.yaml`.
4. Use one package manager only. Delete any `package-lock.json` (npm) left beside `pnpm-lock.yaml`, because it is resolved separately and drifts.
