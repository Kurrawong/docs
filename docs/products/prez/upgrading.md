# Upgrading Prez

This page lists the available versions, the security fixes in each, and what changes when upgrading from an earlier version.

The Prez API and Prez UI are upgraded separately. The API steps depend on how it is deployed; the UI steps are the same either way.

1. Read the things to check for the [API](#things-to-check-api) and [UI](#things-to-check-ui) for every version between the current one and the target.
2. Upgrade the Prez UI first if an entry requires it (see [Prez UI upgrade steps](#upgrade-steps)).
3. Upgrade the Prez API for your deployment method (see [Prez API](#prez-api)).
4. Restart Prez after any data or config load, because Prez reads endpoints, profiles and prefixes at startup.

## Images and Versioning

- **The Prez API** is published as `ghcr.io/rdflib/prez:<version>`, one image per release.
- **The Prez UI packages** (`prez-ui`, `prez-lib`, `prez-components`) are published on npm and released together. Their version numbers are independent of the API's.
- **System and Python packages** in the image are installed when it is built, so each release also picks up newer packages.

### Tested Compatible Versions

| Version | Image | Compatible with | 
| --- | --- | --- |
| 4.26.1 | `ghcr.io/rdflib/prez:4.26.1` | Prez UI 4.3.5 |
| 4.25.3 | `ghcr.io/rdflib/prez:4.25.3` | Prez UI 4.1.4, 4.3.0; Fuseki 5.6.0-1, 6.2.0-1 |
| 4.14.2 | `ghcr.io/rdflib/prez:4.14.2` | Prez UI 4.1.3, 4.3.0; Fuseki 5.6.0-1, 6.2.0-1 |
| 4.9.3 | `ghcr.io/rdflib/prez:4.9.3` | Prez UI 4.1.3; Fuseki 5.6.0-1 |

## Prez API

### Security fixes

Security fixes included in each Prez API image release.

| Version | Package | Issue | Fixed version |
| --- | --- | --- | --- |
| 4.26.1 | python-multipart | [Denial of service and parameter smuggling advisories](https://github.com/Kludex/python-multipart/security/advisories) | 0.0.31 |
| 4.25.2 | certifi | [eMudhra emSign CA certificate incident](https://discuss.python.org/t/information-for-python-users-regarding-emudhra-emsign-ca-certificate-security-incident/109576) | 2026.10.19 |
| 4.25.2 | pip | [eMudhra emSign CA certificate incident](https://discuss.python.org/t/information-for-python-users-regarding-emudhra-emsign-ca-certificate-security-incident/109576) | 26.2.2 |

### Upgrade steps (Container image)

For [container image](deploying/container-image.md) deployments, on any host.

Change the Prez API image tag to the target version, then redeploy. Package versions inside the image are fixed by that release.

### Upgrade steps (Azure Functions)

For [Azure Functions](deploying/azure-functions.md) deployments. The steps depend on where the Prez code comes from.

**From the Prez repository:** check out the target release tag and republish with `azure/publish_or_start.sh`. Package versions are fixed by that release's lockfile, as with the container image.

**From your own project:** your project's lockfile decides every package version, not the Prez release. Bumping Prez only changes the packages its new version requires, so relock with `--upgrade` to also pick up fixes in other dependencies.

1. In `pyproject.toml`, change the Prez `rev` to the target tag (e.g. `v4.26.1`).
2. Run `uv lock --upgrade` to move every package to the newest version allowed by Prez's version ranges.
3. If using a bundled pyoxigraph store, rebuild it.
4. Test, then redeploy.

If Dependabot or `uv audit` still flags a package, add a minimum version under `[tool.uv]` and relock:

```toml
[tool.uv]
constraint-dependencies = ["<package>>=<fixed-version>"]
```

The examples use uv, but any tool with a lockfile works.

### Things to check when upgrading { #things-to-check-api }

Not a full list of changes: only what may need action or will look different after upgrading, newest first. Each entry applies when upgrading to that version from an earlier one. Full release notes are on [GitHub](https://github.com/RDFLib/prez/releases).

**4.26**

- **`/sparql` refuses `SERVICE` clauses by default.** Queries with a `SERVICE` clause, or that Prez can't parse (including SPARQL 1.2), get a 400. This only affects `ENABLE_SPARQL_ENDPOINT=true`. To allow `SERVICE` clauses, set `SPARQL_ALLOW_SERVICE_CLAUSE=true`.

**4.25**

- **Requires Prez UI 4.1.4 or later.** Responses now label datatypes (`xsd:string prez:label "string"`), and item pages crash in themes on 4.1.3 or older. See [Prez UI upgrade steps](#upgrade-steps).
- **Lists and concept hierarchies are no longer alphabetical.** Since 4.15.0, responses are written with pyoxigraph, which doesn't keep the sorted order.
- **`POST /cql`** requires a `{"filter": …}` body and `Content-Type: application/json`. This only affects clients that call the API directly; the Prez UI doesn't use it.

**4.14 (From 4.9.3)**

- **Built-in vann prefixes were removed,** so generated CURIEs in URLs can change.
- **Prez's own dropdown JSON-LD and CSV output was removed.** This only affects sites that used these downloads; the theme has to produce them instead.

## Prez UI

### Upgrade steps

Custom themes are built on the Prez UI packages (`prez-ui`, `prez-lib`, `prez-components`), whichever way the API is deployed. Deploying Prez UI isn't covered in these docs yet (see [Prez UI](ui.md)).

`package.json` ranges set which versions are allowed, `overrides` in `pnpm-workspace.yaml` set minimum versions for packages your dependencies pull in, and `pnpm-lock.yaml` records the exact versions installed. These steps are for pnpm 11 and later, which ignore the `pnpm` field in `package.json`, so move any `pnpm.overrides` from there to `pnpm-workspace.yaml`. On pnpm 10 and earlier, keep overrides under `pnpm.overrides` in `package.json` instead.

**Version ranges**

- Keep the three Prez UI packages on the same `~` range (e.g. `"~4.1.4"`), which allows patch releases only. A `^` range allows 4.2 and later, which use Nuxt 4, Tailwind 4 and reka-ui, and break themes built for 4.1.x (see [Things to check](#things-to-check-ui)).
- Replace `"vue": "latest"` and `"vue-router": "latest"` (from the `create-prez-app` template) with `^` ranges from your lockfile (e.g. `"^3.5.47"` and `"^5.7.1"`), so a regenerated lockfile can't pull in a new major version. On Prez UI 4.1.x (Nuxt 3), also add the overrides `vue: $vue` and `vue-router: $vue-router`. Otherwise regenerating the lockfile pulls in vue-router 5, which Nuxt 3 doesn't use.

**Steps**

1. Set the Prez UI version ranges in `package.json` to the target version.
2. Run `pnpm update` to move everything to the newest versions within those ranges. `pnpm install` alone keeps the existing lockfile, and `pnpm update --latest` ignores the ranges, so avoid both for upgrades.
3. If a flagged package still isn't fixed, add an override to `pnpm-workspace.yaml`, e.g. `overrides: { "<package>": ">=<fixed-version>" }`, and run `pnpm update` again. `pnpm audit --fix` adds these overrides for you. On Prez UI 4.1.x, its overrides move Nuxt to version 4 and the build fails, so clearing the audit needs the upgrade to 4.2 or later.
4. Test, then commit `package.json`, `pnpm-workspace.yaml` and `pnpm-lock.yaml`.

### Things to check when upgrading { #things-to-check-ui }

Not a full list of changes: only what may need action or will look different after upgrading, newest first. Full release notes are on [GitHub](https://github.com/RDFLib/prez-ui/releases).

**4.2 and 4.3 (From 4.1.x)**

- **Custom themes need porting to Nuxt 4, Tailwind 4 and shadcn-vue 2** (from 4.2.0). Follow Prez UI's [upgrade guide](https://github.com/RDFLib/prez-ui/blob/main/docs/upgrade.md), which applies to all 4.1.x versions.
- **Builds need Node 22.22.3 or later (or 24.15 or later), and pnpm 11 or later.** Update the Node and pnpm versions in CI to match, and allow esbuild's install script with `allowBuilds: { esbuild: true }` in `pnpm-workspace.yaml` (`pnpm approve-builds` adds it).
- **4.3.3 requires Vue Router 5 and no longer uses `@nuxtjs/color-mode` or `@triply/yasgui`.** The upgrade guide doesn't cover this. Remove from the theme:
    - `nuxt.config.ts`: `"@nuxtjs/color-mode"` in `modules`, and the `@triply/yasgui` entry in `vite.optimizeDeps`.
    - `package.json`: the `@nuxtjs/color-mode` and `@triply/yasgui` dependencies, any overrides for them, and any `vue-router` 4 pin or override.

    Prez UI includes `@zazuko/yasgui` itself, so the theme doesn't need to add it.
