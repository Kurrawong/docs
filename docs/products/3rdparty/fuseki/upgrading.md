# Upgrading Fuseki

Fuseki is upgraded by changing the Fuseki image tag. This page lists the available versions, the security fixes in each, and what changes when upgrading from an earlier version.

## Images and Versioning

- **Fuseki** is published as `ghcr.io/kurrawong/fuseki:<jena version>-<build>`, built from [fuseki-container-image](https://github.com/Kurrawong/fuseki-container-image).
- **Jena and its libraries** (including Jetty and Shiro) come from the Jena release named in the tag.

### Tested Compatible Versions

| Version | Image | Compatible With |
| --- | --- | --- | 
| 6.2.0-1 | `ghcr.io/kurrawong/fuseki:6.2.0-1` | Prez 4.14.2, 4.25.2 |
| 6.2.0-0 | `ghcr.io/kurrawong/fuseki:6.2.0-0` | Not tested separately; same Jena build as 6.2.0-1 |
| 5.6.0-1 | `ghcr.io/kurrawong/fuseki:5.6.0-1` | Prez 4.9.3, 4.14.2, 4.25.2 |

### Security fixes

| Version | Package | Issue | Fixed version |
| --- | --- | --- | --- |
| 6.2.0-1 | zlib | CVE-2026-4738 | 1.4-r0 |
| 6.2.0-0 | jetty-security | CVE-2026-10050 | 12.1.11 |
| 6.2.0-0 | jetty-http | CVE-2026-2332 | 12.1.11 |
| 6.2.0-0 | shiro-core | CVE-2026-49268 | 2.2.1 |

## Upgrade steps

1. Read the [things to check](#things-to-check-when-upgrading) for every version between the current one and the target.
2. Back up the data, then change the Fuseki image tag to the target version.
3. Restart Prez after Fuseki, because Prez reads endpoints, profiles and prefixes at startup.

## Things to check when upgrading

Not a full list of changes: only what may need action or will look different after upgrading, newest first. Each entry applies when upgrading to that version from an earlier one. Full release notes are on [GitHub](https://github.com/Kurrawong/fuseki-container-image/releases).

**6.2.0-1**

- No configuration change.

**6.x (From 5.x)**

- **Login is required by default.** The stock `shiro.ini` requires HTTP Basic login for everything. Set `ADMIN_PASSWORD`, and give clients the login (Prez: `SPARQL_USERNAME` and `SPARQL_PASSWORD`).
- **Custom startup scripts:** if an image built on top of this one starts Fuseki with `org.apache.jena.fuseki.cmd.FusekiCmd`, switch to `org.apache.jena.fuseki.main.cmds.FusekiServerCmd`. Jena 6 removed the old class; `--config=<file>` still works.
