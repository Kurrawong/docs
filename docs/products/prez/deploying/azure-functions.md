# Deploying Prez to Azure Functions

Prez can run as an Azure Function App, using the files in the Prez repository's [`azure/`](https://github.com/RDFLib/prez/tree/main/azure) directory to wrap the Prez API as a function.

To run the published container image instead, see [Container image](container-image.md). For upgrading, see [Upgrading: Azure Functions](../upgrading.md#upgrade-steps-azure-functions).

## Components

One Function App, deployed from a folder containing:

| File | Purpose |
| --- | --- |
| `function_app.py`, `patched_asgi_function_wrapper.py`, `host.json` | From the Prez repository's `azure/` directory |
| `requirements.txt` | Prez's dependencies, exported from a lockfile |
| Prez | Either the `prez/` source folder, or the `prez` package listed in `requirements.txt` |

The Prez code can come from either:

- **The Prez repository itself.** `azure/publish_or_start.sh` builds the folder from Prez's source and lockfile. Package versions are fixed by the Prez release, as with the container image.
- **Your own project**, which depends on Prez pinned to a release tag, e.g. `prez = { git = "https://github.com/RDFLib/prez.git", rev = "v4.26.1" }`, with the `azure/` files copied in. Your project's lockfile decides every package version. The examples below use uv, but any tool with a lockfile works.

## Data source

Prez reads data from either:

- **A remote SPARQL endpoint**, such as Fuseki, set with `SPARQL_ENDPOINT`. This is the default.
- **A bundled pyoxigraph store**: an Oxigraph data directory built at deploy time with the `oxigraph` CLI and packaged with the app. Set `SPARQL_REPO_TYPE=pyoxigraph_persistent` and `PYOXIGRAPH_DATA_DIR`. Function App storage is read-only, so `function_app.py` must be extended to copy the store to a writable path (e.g. `/tmp`) at startup.

## Deployment

### From the Prez repository

From the root of the Prez repository, run:

```bash
./azure/publish_or_start.sh publish <function-app-name>
```

This copies the `azure/` files, the `prez/` source and the lockfile into `./build`, exports `requirements.txt`, and publishes with a remote build, so Azure installs the packages. Use `start` instead of `publish` to run locally.

### From your own project

1. Export the locked dependencies: `uv export --output-file requirements.txt`.
2. Either install them into the folder (`uv pip install --target .python_packages/lib/site-packages -r requirements.txt`), or let Azure install them with a remote build.
3. If using a bundled store, build it, e.g. `oxigraph load --location pyoxigraph_data_dir --file data.ttl`.
4. Publish the folder, e.g. with the [`Azure/functions-action`](https://github.com/Azure/functions-action) GitHub Action or `func azure functionapp publish <app-name>`.

## Prez UI

Prez UI is deployed separately from the API, and its deployment isn't covered in these docs yet; see [Prez UI](../ui.md). Compatible versions are listed in [Upgrading](../upgrading.md#tested-compatible-versions), and theme upgrades in [Upgrading: Prez UI](../upgrading.md#upgrade-steps).

## Upgrading

Check out or pin the new Prez release, relock if using your own project, rebuild any bundled store, then republish. See [Upgrading: Azure Functions](../upgrading.md#upgrade-steps-azure-functions).
