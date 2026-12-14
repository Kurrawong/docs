# Deploying Prez from the Container Image

Prez is published as a container image, `ghcr.io/rdflib/prez:<version>`, which runs on any container host. Package versions are fixed by the Prez release, and you upgrade by changing the image tag.

To run Prez as an Azure Function App instead, see [Azure Functions](azure-functions.md). For upgrading, see [Upgrading: Container image](../upgrading.md#upgrade-steps-container-image).

## Components

| Container | Image | Purpose |
| --- | --- | --- |
| Fuseki | `ghcr.io/kurrawong/fuseki-geosparql:latest` | Knowledge graph (SPARQL endpoint) |
| Prez | `ghcr.io/rdflib/prez:<version>` | Prez API, reading from Fuseki |

## Data source

Prez is not a knowledge graph itself, so it reads data from a SPARQL endpoint set with `SPARQL_ENDPOINT`. This guide uses [Apache Jena Fuseki](../../3rdparty/fuseki/index.md), with an in-memory dataset called `/demods`.

## Deployment

### 1. Run Fuseki

| Setting | Value |
| --- | --- |
| Image | `ghcr.io/kurrawong/fuseki-geosparql:latest` |
| Startup command | `/opt/java-minimal/bin/java -cp /opt/fuseki/fuseki-server.jar org.apache.jena.fuseki.cmd.FusekiCmd --mem /demods` |
| Port | `3030` |

The startup command runs the Fuseki server jar with an in-memory dataset called `/demods`. Open Fuseki in a browser to reach its admin interface.

!!! warning
    The default username and password for this Fuseki container is admin:admin

### 2. Run Prez

| Setting | Value |
| --- | --- |
| Image | `ghcr.io/rdflib/prez:<version>`, e.g. `ghcr.io/rdflib/prez:4.25.2` |
| `SPARQL_ENDPOINT` | `<fuseki-url>/demods` |
| Port | `8000` |

Browse to Prez. It should return a response in Turtle.

### Next steps

- Upload data to Fuseki using the admin interface.
- Explore the Prez API at the `/docs` endpoint.
- Persist Fuseki data by mounting a volume or file share.
- Deploy Prez UI for a graphical interface on top of the Prez API (see [Prez UI](#prez-ui)).

## Hosts

The steps above apply to any container host. Host-specific settings:

### Azure App Service

Both containers run as web apps on one App Service Plan (Basic B1 is enough for a demo). If you haven't done this before, see Microsoft's guide to [creating a web app from a custom container image](https://learn.microsoft.com/en-us/azure/app-service/quickstart-custom-container?tabs=dotnet&pivots=container-linux-azure-portal#3---deploy-to-azure) and to [setting environment variables](https://learn.microsoft.com/en-us/training/modules/configure-web-app-settings/2-configure-application-settings).

1. For each web app, under **Container** set:

    | Field | Value |
    | --- | --- |
    | Image source | Other container registries |
    | Registry server URL | `https://ghcr.io` |
    | Image and tag | `kurrawong/fuseki-geosparql:latest` or `rdflib/prez:<version>` |
    | Startup command | Fuseki only: the startup command above |

2. Set `WEBSITES_PORT` to the container's port (`3030` for Fuseki, `8000` for Prez), so App Service forwards traffic on port 443 to it.
3. Set Prez's `SPARQL_ENDPOINT` to `https://<fuseki-app-name>.azurewebsites.net/demods`.

## Prez UI

Prez UI is deployed separately from the API, and its deployment isn't covered in these docs yet; see [Prez UI](../ui.md). Compatible versions are listed in [Upgrading](../upgrading.md#tested-compatible-versions), and theme upgrades in [Upgrading: Prez UI](../upgrading.md#upgrade-steps).

## Upgrading

Change the Prez image tag to the target version, then restart. See [Upgrading: Container image](../upgrading.md#upgrade-steps-container-image), and [Upgrading Fuseki](../../3rdparty/fuseki/upgrading.md) for the Fuseki image.
