<p align="center"><img src="assets/banner.svg" width="100%" alt="Climate: 3,754 API endpoints for AI agents. agentpopulation.com."></p>

# Climate API endpoints

**3,754 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 615 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Climate_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 3,754.

Selection rule: rows whose title contains one of these words: `climate`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Climate_API_Endpoints_AgentPopulation_part01.csv.gz` | 3,754 |
| `data/Climate_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Climate_API_Services_AgentPopulation.csv` | 615 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| gis.odot.state.or.us | gis.odot.state.or.us | 275 |
| lro.hydroserver.org | lro.hydroserver.org | 187 |
| geodata.natureserve.org | geodata.natureserve.org | 132 |
| gis.chesapeakebay.net | gis.chesapeakebay.net | 111 |
| ArcGIS organization 8VDdPjg7lKBieTnu | services2.arcgis.com | 109 |
| nz-maps.wsp.com | nz-maps.wsp.com | 108 |
| hda.data.destination-earth.eu | hda.data.destination-earth.eu | 100 |
| ODYSEA LLC (ArcGIS Online) | services5.arcgis.com | 95 |
| ArcGIS organization cpyRdAfuizCFzBhp | services7.arcgis.com | 90 |
| mapprod.environment.nsw.gov.au | mapprod.environment.nsw.gov.au | 71 |

## Examples

- [Concerns about the climate by gender, region and year. Percentage (%)](https://fohm-app.folkhalsomyndigheten.se/Folkhalsodata/api/v1/sv/A_Folkhalsodata/I_miljohalsabarn/KlimatMHEb/klimatMHEbxreg.px) · fohm-app.folkhalsomyndigheten.se · 2026-12-16
- [agol/Climate / No Data](https://gis.odot.state.or.us/arcgis1006/rest/services/agol/Climate/MapServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.odot.state.or.us · 2026-12-16
- [Climate change UK impacts 10 year flood](https://services.arcgis.com/XSeYKQzfXnEgju9o/arcgis/rest/services/Climate_change_UK_impacts___10_year_flood/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri UK Education (ArcGIS Online) · 2026-12-17
- [Local scale Climate Change Corridors](https://services1.arcgis.com/45BBL0CBuLJvmjvS/arcgis/rest/services/Local_scale_Climate_Change_Corridors/FeatureServer/35/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Society for Conservation GIS (ArcGIS Online) · 2026-12-19
- [Waikato Climate Data (1991 2021) JC](https://services7.arcgis.com/edAB3FD1ppDpOpfM/arcgis/rest/services/Waikato_Climate_Data_%281991_2021%29_JC/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization edAB3FD1ppDpOpfM · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 3,549, geojson 108, xml 57, csv 40.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
