<p align="center"><img src="assets/banner.svg" width="100%" alt="Bridges and culverts: 12,896 API endpoints for AI agents. agentpopulation.com."></p>

# Bridges and culverts API endpoints

**12,896 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,932 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Bridges_and_culverts_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 12,896.

Selection rule: rows whose title contains one of these words: `bridge, bridges, culvert, culverts`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Bridges_and_culverts_API_Endpoints_AgentPopulation_part01.csv.gz` | 12,896 |
| `data/Bridges_and_culverts_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Bridges_and_culverts_API_Services_AgentPopulation.csv` | 2,932 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| nrfaapps.ceh.ac.uk | nrfaapps.ceh.ac.uk | 187 |
| arcserver2.mccormicktaylor.com | arcserver2.mccormicktaylor.com | 148 |
| data.stategrowth.tas.gov.au | data.stategrowth.tas.gov.au | 146 |
| ArcGIS organization bB9Y1bGKerz1PTl5 | services2.arcgis.com | 128 |
| gisweb.charlottesville.org | gisweb.charlottesville.org | 126 |
| ArcGIS organization fxnFqGOVRzV4g6ac | services5.arcgis.com | 104 |
| cmtmaps.cmtengr.com | cmtmaps.cmtengr.com | 96 |
| ArcGIS organization HmwnYiJTBZ4UkySc | services1.arcgis.com | 95 |
| gis.auglaizecounty.org | gis.auglaizecounty.org | 91 |
| HNTB GeoShare (ArcGIS Online) | services.arcgis.com | 86 |

## Examples

- [MTA Bridges and Tunnels Collisions: Beginning 2019](https://data.ny.gov/resource/2wqd-qady.json?$limit=5) · data.ny.gov · 2026-12-16
- [MitchellCoNC BigRockCrk Bridges AdditionalCrossings View](https://services9.arcgis.com/KxdxEENNmnYRWfSd/arcgis/rest/services/MitchellCoNC_BigRockCrk_Bridges_AdditionalCrossings_View/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization KxdxEENNmnYRWfSd · 2026-12-19
- [Bridges](https://services3.arcgis.com/6Y56Ohy0RCFlntCT/arcgis/rest/services/Roadway_Assets_DSP/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · El Paso County - DPW GIS (ArcGIS Online) · 2026-12-19
- [clip Bridge](https://services3.arcgis.com/yUO319MW1EpMxPH5/arcgis/rest/services/SmithDorrienParksData_gdb/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · SweetTech Engineering Consultants (ArcGIS Online) · 2026-12-20
- [GDC\_Utilities/flood\_control\_ext / Culvert Under Stopbank](https://maps.gdc.govt.nz/hosting/rest/services/GDC_Utilities/flood_control_ext/MapServer/20/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.gdc.govt.nz · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 12,560, geojson 174, csv 115, xml 47.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
