# lynx-app

A ResearchSpace platform app, deployed as a docker container volume alongside the platform.

## Structure

```
lynx-app/
  plugin.properties        # mandatory app descriptor (plugin.id, provider, version, dependencies)
  config/
    page-layout/            # *.hbs page-layout templates (compiled & cached, restart required)
    repositories/            # repository config .ttl files (e.g. default.ttl)
    services/                 # Ephedra service config .ttl files
  data/
    templates/                # *.html templates, hot-reloaded (no restart needed)
  assets/                      # static assets, hot-reloaded (no restart needed), served at /assets/
    webgis/index.html          # WebGIS dello scavo (OpenLayers), shown in the page lynx:webgis-scavo
  images/                      # app images (server?)
  lib/                          # custom *.jar artefacts (custom services, JDBC drivers, etc.)
  fields/                      # field definitions exported from ResearchSpace (not deployed)
```

## WebGIS dello scavo

`assets/webgis/index.html` is a single page (OpenLayers and proj4 from jsDelivr) shown in the template
`lynx:webgis-scavo?site=<site IRI>` and also usable alone at `/assets/webgis/index.html?site=<site IRI>[&us=<US IRI>]`.

- the US, their trench, area, type (positive/negative from the Matrix), descriptions, photo and the US above and
  below come from the SPARQL endpoint of ResearchSpace (same server, same login);
- the layers (trenches, US polygons, points, orthophotos; from shapefiles or GeoPackages) come from `/assets/gis/<site>/layers.json`, made by
  `lynx gis` in source-data-transformer and copied to `runtime-data/assets/gis/` with the command printed by
  `lynx pubblica` (they are not in this repository). Without layers the page shows the site and the list of the US.

Tools: layer list with transparency, street/satellite base maps, filters (trench, area, type), search by US number,
info card with links to the record, the Matrix and the knowledge map, colour by type or trench, legend, distance and
area measures, coordinates in the reference system of the layers and WGS84, export of the filtered US (GeoJSON, CSV).

## Field definitions

`fields/` keeps the field definitions used by the templates (`http://www.lynx-platform.com/field/...`),
as exported from ResearchSpace (Field Definitions page, export as TriG):

| File | Fields |
|------|--------|
| `fields/e18_us_fields.trig` | objects (E18) and stratigraphic units (`us_*`) |
| `fields/artwork_fields.trig` | artworks (`artwork_*`, E22) |
| `fields/archival_unit_fields.trig` | archival units (E78) and their components (E22), SARI archival unit: `signature`, `has_part`, `sample_data`, `paper_mill`, ... |

They are not copied by the deploy workflow: field definitions live in the platform database, so
after changing them in ResearchSpace export them again over these files, and import them from
the Field Definitions page on a new installation. Older exports are in the git history.

`plugin.id` must equal the folder/app name (`lynx-app`) once deployed under the platform's `/apps` directory.

## Deployment

On every push to `main` (or from **Run workflow**), [.github/workflows/deploy.yml](.github/workflows/deploy.yml)
runs on a self-hosted Linux runner and syncs this app into the ResearchSpace runtime data
directory. It updates changed files in `plugin.properties`, `assets/`, `config/`, `data/`,
`images/`, and `lib/`. It does not delete files from the runtime.

ResearchSpace restarts only when `config/`, `lib/` or `plugin.properties` changed: templates
(`data/`), `assets/` and `images/` are hot-reloaded, so a template change is live as soon as it is
synced, without downtime. To force a restart, use **Run workflow** with *restart* checked.
The workflow then waits for the service to respond. Pushes that touch only other files
(README, `fields/`) do not deploy, and deploys run one at a time.

### Runner configuration

Set `RESEARCHSPACE_COMPOSE_ROOT` in the runner environment to the directory containing the
`researchspace/` checkout. If unset, the workflow uses its configured default, which may be
specific to the runner.

The deployment target is derived from that directory:

```text
/path/to/compose-root/researchspace/runtime-data
```

Override the workflow's
default path with `RESEARCHSPACE_COMPOSE_ROOT` rather than editing the workflow for a
runner-specific location.

### Runner requirements 

- `rsync` must be installed on the runner, and the runner user must be able to run
  `sudo -n rsync` without a password (runtime-data belongs to the container user), e.g.
  `/etc/sudoers.d/github-runner-rsync`: `runner ALL=(root) NOPASSWD: /usr/bin/rsync`.
- Docker Compose must be available to the runner user. They need permission to
  restart the `researchspace` service.
- The service must respond at `http://localhost:10214/` for the verification step to pass.


