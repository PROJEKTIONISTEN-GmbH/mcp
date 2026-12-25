# MobilityMCP

[![MobilityMCP MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/eu.projektionisten/mobility/badges/score.svg)](https://glama.ai/mcp/connectors/eu.projektionisten/mobility)

<!-- summary:begin (generated) -->

Public transport in Germany, Austria, Switzerland and the countries around them whose timetables are read, as one MCP tool set: journeys, departure boards and line courses, disruption reports, the place, address and time resolution they need, and a vicinity search that answers with nearby stops, places and sharing offers — the last of those with the free stock currently reported for them.

<!-- summary:end -->

* **Endpoint:** `https://ai.projektionisten.eu/mmcp`
* **Transport:** MCP over streamable HTTP
* **Credential:** OAuth 2.1, or an API key as `Authorization: Bearer <your-key>`
* **Registry entry:** [`server.json`](server.json)
* **Setup:** [`llms-install.md`](llms-install.md) · **Prompts:** [`examples.md`](examples.md)
* **Listed in:** [Smithery](https://smithery.ai/servers/kaufmann/MobilityMCP) · [Glama](https://glama.ai/mcp/connectors/eu.projektionisten/mobility)

## What it reaches, and where it stops

This matters more than the feature list, because an agent that does not know
where the data ends invents the rest.

* **Journeys, departures and line courses cover Germany and the countries around it
  whose timetables are read**, Austria and Switzerland among them — long-distance
  and cross-border services included, München to Bozen over the Brenner or Aachen
  to Brussels. Real-time data — delays, cancellations, platform
  changes, notices — comes where a source delivers it; elsewhere rides come from
  the timetable alone — **no real time**. Which countries those are is not written
  down here, because it changes with the sources: the server's handshake names,
  country by country, the ones whose timetable is read and for which of them real
  time comes, read off the routing service as it runs, and so does the routing
  section of the guide (`get_usage_guide`). Every ride names its source, and each
  answer says when each source's timetable was last updated. A place outside these
  countries is not covered, and the answer says which countries are.
* **Beyond the German border, the place tools find the places.** `resolve_location`,
  `search_place` and `reverse_geocode` know the places of every country whose
  timetable is read; `nearby` searches Germany only, and the sharing stock and
  park-and-ride sites come from German feeds.
* **Disruption reports reach as far as their sources do, and each answer says how
  far that is.** An empty disruption answer **is not an all-clear** where no
  source covers the place — every answer says in its own `coverage` field (with
  `coverage_regions`) what it can speak for, and your agent should pass that on
  rather than read silence as "no disruptions".
* **Tour suggestions anywhere in Germany — not in Austria or Switzerland.**
  `suggest_tour` proposes tours through the places around a start, from
  OpenStreetMap and the DZT's knowledge graph, in Lower Saxony also from the
  Niedersachsen-Hub. A start abroad is answered `no_region`. Each place names the
  records it comes from, with licence and holder; descriptions, opening hours and
  prices are not part of the answer.
* **Public charging stations in Germany, not in Austria or Switzerland.**
  `find_charging_stations` lists the stations of the Bundesnetzagentur's register
  around a point: operator, address, charging points, the highest power of a plug,
  the plugs, and opening hours where the register states them. Every station
  carries the credit „Bundesnetzagentur.de (CC BY 4.0)“, which is shown with it.
  Each station also names its occupancy as its operators report it under the AFIR.
  That is the state with the time it was reported, the power and the price without
  a contract of each point, how the report was matched to the station, and the
  credit of that source. A point counts as free
  only with a report not older than ten minutes; otherwise the occupancy is
  unknown. `available: true` lists only the stations with a free point. The same
  register lets `connections` park the own car only at a park-and-ride site with a
  station (`park_and_ride_charging`) and name the power of each plug there. For a
  trip by electric car, `suggest_tour` suggests only lodgings with one near
  (`electric_car`). Where an answer names the occupancy at a site or a lodging,
  it names it with the time of the report and as no promise for the arrival.
* **How far one gets, in Germany — not in Austria or Switzerland.**
  `find_reachable_stops` names the stops reached from a point: how many there are,
  the soonest, and the farthest in each direction. On foot, by bicycle or by car
  it takes up to 60 minutes, by bus and train up to 90. It answers with stops and
  places, not with an area to draw. Whether one particular place is in reach,
  `connections` says.
* **Round trips of a wished length, in Germany, Austria and Switzerland.**
  `find_round_trips` names up to three ways from a point back to it, on foot (up
  to 40 km) or by bicycle (up to 120 km), by length or by duration. The length it
  names is the one of the way, not the one wished for. It tells trips of one length
  apart by the direction each leads in and by the streets only that one takes. It names
  no metres of climb.
* **Several places as one day tour, in the best order on request.** `day_tour` joins
  2 to 20 places the user names, with their stays and time windows, into one plan with
  one journey between each two. With `best_order` it finds the order that ends
  earliest, on foot, by bicycle or by car; it does not order by bus and train. The
  first place stays the first, and the last stays the last unless the tour returns to
  the start. It suggests no places; `suggest_tour` does.
* **Turn-by-turn directions only on request.** An answer of `connections` carries
  no turn-by-turn instructions. Name one journey by its `id` under `turn_by_turn`,
  and each of its walks, bicycle rides and drives says them. Each sentence comes as
  the routing writes it, with the metres and seconds to the next.
* **Nothing but mobility.** Weather, tides and tourism content are not here;
  that is [TourismMCP](../tourismmcp/README.md).
* **No writing.** Every tool queries a timetable and changes nothing.

Three things the server insists on, and that a good prompt does not fight:

1. **Resolve first, then ask.** `connections`, `departures` and `disruptions`
   take ids and coordinates, not free text. Turn a name into an id with
   `resolve_location`, an area into coordinates with `search_place`, and a
   phrase like „morgen früh" into an instant with `link_datetime`.
2. **An empty result is an intermediate state.** Each tool's description lists
   what commonly causes one — a filter that is too narrow, a time nothing runs
   at, an id the routing does not know.
3. **Quote only what an answer carries.** Lines, times, stops, platforms and
   disruption texts come out of a tool result, never out of the model.

## The tools

<!-- tools:begin (generated from the server's tools/list) -->

19 tools. The full description of each — arguments, limits, what may be quoted from an answer — is in [`tools.md`](tools.md).

| Tool | Name |
|---|---|
| Stadt oder Region suchen | `search_place` |
| Ort auflösen | `resolve_location` |
| Umgebung einer Koordinate | `nearby` |
| Koordinate benennen | `reverse_geocode` |
| Verbindung suchen | `connections` |
| Abfahrtstafel lesen | `departures` |
| Störungen abfragen | `disruptions` |
| Linienverlauf abfragen | `line_course` |
| Touren vorschlagen | `suggest_tour` |
| Ladesäulen finden | `find_charging_stations` |
| Erreichbare Haltestellen finden | `find_reachable_stops` |
| Rundwege finden | `find_round_trips` |
| Tagesroute planen | `day_tour` |
| Zeitangabe auflösen | `link_datetime` |
| Anleitung lesen | `get_usage_guide` |
| Verbindung anzeigen | `show_connections` |
| Abfahrtstafel anzeigen | `show_departures` |
| Verbindung schlank anzeigen | `show_connections_slim` |
| Rundwege anzeigen | `show_round_trips` |

<!-- tools:end -->

Four of them — the ones whose name begins with `show_` — answer the same data
*and* an application view beside it, for a host that draws rather than prints.
A host that does not draw ignores the view and reads the data.

Beyond the tools, the server publishes reference material as MCP resources: the
usage guide (`guide://mobilitymcp/usage`), the answer schema of every tool
(`schema://mmcp/<tool>`) for a client that validates rather than reads, and the
source list below (`attribution://mobilitymcp/sources`).

## Sources and licences

The answers carry third-party data. The licences require the source to be named
where the data is shown — also when a model sits in between. Each answer that
carries sourced data repeats these notices machine-readably in its
`attribution` field, and a rendered map image carries them in its pixels.

| Source | Licence | Notice to pass on |
|---|---|---|
| OpenStreetMap | ODbL-1.0 (<https://www.openstreetmap.org/copyright>) | `© OpenStreetMap contributors` |
| BKG (Bundesamt für Kartographie und Geodäsie), Verwaltungsgebiete 1:25 000 (VG25) — the official areas of Germany a place is named by | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `© BKG (2026) CC BY 4.0, Datenquellen: https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/datenquellen_vg25.pdf (Daten verändert)` |
| BKG (Bundesamt für Kartographie und Geodäsie), Verwaltungsgebiete 1:250 000 mit Einwohnerzahlen (VG250-EW) — the population of those areas | DL-DE/BY-2.0 (<https://www.govdata.de/dl-de/by-2-0>) | `© BKG (2026) dl-de/by-2-0, Datenquellen: https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/datenquellen_vg_nuts.pdf (Daten verändert)` |
| DELFI e.V. — nationwide timetable and real-time data | CC-BY-4.0 (<https://www.opendata-oepnv.de/>) | `CC BY 4.0 © DELFI e.V.` |
| LGLN (Landesamt für Geoinformation und Landesvermessung Niedersachsen) — DOM1, DGM1 and DOP20, the layers the shade of a street in Lower Saxony is reckoned from | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `© GeoBasis-DE/LGLN 2026, Daten geändert` beside a way that says its shade (see below) |
| Landesamt GeoInformation Bremen — DOM1, DGM1 and DOP-CIR, the layers of the shade in Bremen | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `© Landesamt GeoInformation Bremen 2026, CC BY 4.0 (Daten verändert)` beside a way that says its shade (see below) |
| Meta and the World Resources Institute — High Resolution Canopy Height Maps, the tree crowns of the layers of the shade in Bremen | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `© Meta, World Resources Institute (Tolan et al. 2024), CC BY 4.0` beside a way that says its shade (see below) |
| LGLN (Landesamt für Geoinformation und Landesvermessung Niedersachsen), the ground model of Lower Saxony | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `LGLN (2026) Creative Commons Namensnennung – 4.0 International (CC BY 4.0) (Daten verändert)` beside a way that says how far it climbs (see below) |
| Landesamt GeoInformation Bremen, the ground model of Bremen | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `© Landesamt GeoInformation Bremen 2026, Creative Commons Namensnennung 4.0 International (Daten verändert)` beside a way that says how far it climbs (see below) |
| Bayerische Vermessungsverwaltung, the ground model of Bavaria | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `Bayerische Vermessungsverwaltung – www.geodaten.bayern.de, CC BY 4.0 (Daten verändert)` beside a way that says how far it climbs (see below) |
| LGB (Landesvermessung und Geobasisinformation Brandenburg), the ground model of Brandenburg with Berlin | DL-DE/BY-2.0 (<https://www.govdata.de/dl-de/by-2-0>) | `© GeoBasis-DE/LGB, dl-de/by-2-0 (Daten verändert)` beside a way that says how far it climbs (see below) |
| geoland.at, the ground model of Austria, 10 m | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `Datenquelle: geoland.at, CC BY 4.0 (Daten verändert)` beside a way that says how far it climbs (see below) |
| swisstopo, swissALTI3D, the ground model of Switzerland and Liechtenstein, and swissBOUNDARIES3D, their border in the mosaic | opendata.swiss terms_by (OGD swisstopo) (<https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices>) | `© swisstopo` beside a way that says how far it climbs (see below) |
| ČÚZK (Český úřad zeměměřický a katastrální), DMR 4G, the ground model of Czechia | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `© ČÚZK, Digitální model reliéfu České republiky 4. generace (DMR 4G), Creative Commons Uveďte původ 4.0 (Daten verändert)` beside a way that says how far it climbs (see below) |
| ČÚZK, RÚIAN, the border of Czechia in the mosaic | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `© ČÚZK, RÚIAN, Creative Commons Uveďte původ 4.0 (Daten verändert)` beside a way that says how far it climbs (see below) |
| NGI (Nationaal Geografisch Instituut / Institut géographique national), DTM 20m, the ground model of Belgium | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `© NGI, DTM 20m, Creative Commons Attribution 4.0 International (Daten verändert)` beside a way that says how far it climbs (see below) |
| NGI, AdminVector, the border of Belgium in the mosaic | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `© NGI, AdminVector, Creative Commons Attribution 4.0 International (Daten verändert)` beside a way that says how far it climbs (see below) |
| IGN, RGE ALTI® 5 m, the ground model of the Grand Est region | etalab-2.0 (<https://www.data.gouv.fr/pages/legal/licences/etalab-2-0>) | `IGN — RGE ALTI® 5 m, Licence Ouverte / Open Licence version 2.0, Ausgaben 2018-12-07 bis 2021-11-04 (Daten verändert)` beside a way that says how far it climbs (see below) |
| IGN, ADMIN EXPRESS COG, the border of the Grand Est region in the mosaic | etalab-2.0 (<https://www.data.gouv.fr/pages/legal/licences/etalab-2-0>) | `IGN — ADMIN EXPRESS COG (2026), Licence Ouverte / Open Licence version 2.0 (Daten verändert)` beside a way that says how far it climbs (see below) |
| BEV (Bundesamt für Eich- und Vermessungswesen), the border of Austria in the mosaic | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `Datenquelle: BEV, CC BY 4.0 (Daten verändert)` beside a way that says how far it climbs (see below) |
| Kadaster, Bestuurlijke Gebieden, the border of the Netherlands in the mosaic | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `Kadaster, Bestuurlijke Gebieden, Creative Commons Naamsvermelding 4.0 (Daten verändert)` beside a way that says how far it climbs (see below) |
| Mobilitätsverbünde Österreich OG — the timetables of the Austrian transport associations | Datenlizenz Mobilitätsverbünde Österreich (<https://data.mobilitaetsverbuende.at/de/data-sets>) | `Datenquelle: Mobilitätsverbünde Österreich OG` |
| opentransportdata.swiss — the Swiss timetable | Nutzungsbedingungen opentransportdata.swiss (<https://opentransportdata.swiss/de/terms-of-use/>) | `Datenquelle: opentransportdata.swiss` |
| STA – Südtiroler Transportstrukturen AG — the timetable of South Tyrol, published by the Open Data Hub | CC0-1.0 (<https://gtfs.api.opendatahub.com/v1/dataset/sta-time-tables>) | `Datenquelle: STA – Südtiroler Transportstrukturen AG (Open Data Hub)` |
| STA – Südtiroler Transportstrukturen AG — the timetable of South Tyrol as NeTEx in the German profile (VDV 462), from the STA's own server, from the 2027 timetable year on | none stated (<ftp://ftp.sta.bz.it/netex/>) | `Datenquelle: STA – Südtiroler Transportstrukturen AG (NeTEx, VDV 462)` |
| STA – Südtiroler Transportstrukturen AG — South Tyrol's on-demand buses (CallBus) as GTFS-Flex: the area served, the time windows and the booking, from the STA's own server | none stated (<ftp://ftp.sta.bz.it/gtfs/>) | `Datenquelle: STA – Südtiroler Transportstrukturen AG (GTFS-Flex)` |
| SkyAlps — the flights from Bolzano, published by the Open Data Hub | CC0-1.0 (<https://gtfs.api.opendatahub.com/v1/dataset/skyalps-flight-data>) | `Datenquelle: SkyAlps (Open Data Hub)` |
| ummadum — the shared rides offered in South Tyrol, via Amarillo, published by the Open Data Hub | CC0-1.0 (<https://gtfs.api.opendatahub.com/v1/dataset/ummadumm-data>) | `Datenquelle: ummadum (Amarillo, Open Data Hub)` |
| Administration des transports publics (Luxembourg) — the timetable of Luxembourg, published on data.public.lu | CC0-1.0 (<https://data.public.lu/en/datasets/horaires-et-arrets-des-transport-publics-netex/>) | `Datenquelle: Administration des transports publics Luxembourg (data.public.lu)` |
| Rejseplanen A/S — the timetable of Denmark, from Denmark's national access point | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `Datenquelle: Rejseplanen A/S (Dataudveksleren), CC BY 4.0` |
| Entur — the timetable of Norway with the national stop register | NLOD-2.0 (<https://data.norge.no/nlod/en/2.0>) | `Datenquelle: Entur (Norwegen), NLOD 2.0` |
| PKP Polskie Linie Kolejowe S.A. — timetable, operation and disruptions of the railway in Poland | terms of the Open Railway Data API (<https://pdp-api.plk-sa.pl/api/v1/terms/html>) | `Datenquelle: PKP Polskie Linie Kolejowe S.A.` |
| NMBS/SNCB — the railway in Belgium, via the open-data portal of the Belgian Mobility Company | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `Datenquelle: NMBS/SNCB – Open Data (Belgian Mobility Company), CC BY 4.0` with the date of the version (see below) |
| STIB-MIVB — metro, tram and bus in Brussels, via the open-data portal of the Belgian Mobility Company | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `Datenquelle: STIB-MIVB – Open Data (Belgian Mobility Company), CC BY 4.0` with the date of the version (see below) |
| De Lijn — bus and tram in Flanders, via the open-data portal of the Belgian Mobility Company | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `Datenquelle: De Lijn – Open Data (Belgian Mobility Company), CC BY 4.0` with the date of the version (see below) |
| LETEC — bus in Wallonia, via the open-data portal of the Belgian Mobility Company | CC-BY-4.0 (<https://creativecommons.org/licenses/by/4.0/>) | `Datenquelle: LETEC – Open Data (Belgian Mobility Company), CC BY 4.0` with the date of the version (see below) |
| Samtrafiken — the timetable and the stop register of Sweden, via Trafiklab | CC0-1.0 (<https://creativecommons.org/publicdomain/zero/1.0/>) | `Datenquelle: Trafiklab/Samtrafiken` |
| OVapi — GTFS-NL, the timetable of the Netherlands | CC0-1.0 (<https://creativecommons.org/publicdomain/zero/1.0/>) | `Datenquelle: OVapi (GTFS-NL)` |
| CIS JŘ (Ministry of Transport of the Czech Republic) — the timetables of Czechia | CC0-1.0 (<https://creativecommons.org/publicdomain/zero/1.0/>) | `Datenquelle: Ministerstvo dopravy ČR – CIS JŘ` |
| Fluo Grand Est — the timetable of the Grand Est region: TER trains and buses, the interurban buses of the départements and the urban networks | Licence Ouverte 2.0 (<https://www.etalab.gouv.fr/licence-ouverte-open-licence/>) | `Datenquelle: Région Grand Est – Fluo Grand Est, Licence Ouverte 2.0` with the date of the version (see below) |
| MobiData BW (Nahverkehrsgesellschaft Baden-Württemberg) | DL-DE/BY-2.0 (<https://www.mobidata-bw.de/>) | `Datenquelle: MobiData BW, Nahverkehrsgesellschaft Baden-Württemberg (NVBW)` |
| Mobilitätsdatenmarktplatz go.Rheinland | per network (<https://mdd.gorheinland.com/>) | `Datenquelle: Mobilitätsdatenmarktplatz go.Rheinland` |
| The operators of the GBFS feeds behind the sharing stock | per network (<https://gbfs.org/>) | each network's own — every station in an answer carries it |
| Protomaps — the vector base-map build our tiles are cut from | BSD-3-Clause (<https://build.protomaps.com/>) | nothing to name |
| Natural Earth — the small-scale basis of the base map | public domain (<https://www.naturalearthdata.com/>) | nothing to name |

The two rows that say *per network* are the reason the notice travels in the
answer rather than in this table: those sources bundle data under differing
terms, and one blanket notice would be wrong for part of it.

The rows that say *with the date of the version* are sources whose terms ask for
the date of the data beside the notice. A ride of theirs carries that date in
`dataSourceDate` (`YYYY-MM-DD`) beside its `dataSource`, and the answer's
`attribution` — like the note in a map image — names the source with it:
`<notice> – YYYY-MM-DD`.

The rows that say *beside a way that says its shade* are the layers the shadier
(or the sunny) way is reckoned from, with the outlines of OpenStreetMap's
buildings. An answer names them in `attribution` where one of its walks or rides
by bicycle says how it lies to the sun, and only those the data of the answer
was read from: Bremen's beside a way in Bremen, not beside a walk in Hannover.

The rows that say *beside a way that says how far it climbs* are the ground models
the climb of a walk or a ride on one's own is reckoned from (`ascentInMeters`,
`descentInMeters`), and the borders that join the countries' models into one mosaic.
An answer names the ground model of the timetable stand in `attribution` where one of
its ways says how far it climbs, once, and nowhere else. A mosaic is named by the
notices of all its parts, in one text:

* the mosaic of Germany and the countries around it:
  `© GeoBasis-DE / BKG (2026) dl-de/by-2-0 (Daten verändert); LGLN (2026) Creative Commons Namensnennung – 4.0 International (CC BY 4.0) (Daten verändert); © Landesamt GeoInformation Bremen 2026, Creative Commons Namensnennung 4.0 International (Daten verändert); Bayerische Vermessungsverwaltung – www.geodaten.bayern.de, CC BY 4.0 (Daten verändert); © GeoBasis-DE/LGB, dl-de/by-2-0 (Daten verändert); Datenquelle: geoland.at, CC BY 4.0 (Daten verändert); © swisstopo; © ČÚZK, Digitální model reliéfu České republiky 4. generace (DMR 4G), Creative Commons Uveďte původ 4.0 (Daten verändert); © NGI, DTM 20m, Creative Commons Attribution 4.0 International (Daten verändert); IGN — RGE ALTI® 5 m, Licence Ouverte / Open Licence version 2.0, Ausgaben 2018-12-07 bis 2021-11-04 (Daten verändert); © BKG (2026) dl-de/by-2-0, Datenquellen: https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/datenquellen_vg_nuts.pdf (Daten verändert); Datenquelle: BEV, CC BY 4.0 (Daten verändert); Kadaster, Bestuurlijke Gebieden, Creative Commons Naamsvermelding 4.0 (Daten verändert); © ČÚZK, RÚIAN, Creative Commons Uveďte původ 4.0 (Daten verändert); © NGI, AdminVector, Creative Commons Attribution 4.0 International (Daten verändert); IGN — ADMIN EXPRESS COG (2026), Licence Ouverte / Open Licence version 2.0 (Daten verändert)`
* the unified edition of the 16 ground models of the German states (hoehendaten.de):
  `© GeoBasis-DE / BKG (2026) dl-de/by-2-0 (Daten verändert); LGLN (2026) Creative Commons Namensnennung – 4.0 International (CC BY 4.0) (Daten verändert); © Landesamt GeoInformation Bremen 2026, Creative Commons Namensnennung 4.0 International (Daten verändert); Bayerische Vermessungsverwaltung – www.geodaten.bayern.de, CC BY 4.0 (Daten verändert); © GeoBasis-DE/LGB, dl-de/by-2-0 (Daten verändert)`

The BKG's notice on the border of Germany is the one of the population row above.

CC BY 4.0 asks for the address of the licence beside the notice. The answer
writes it in brackets after the licence, and adds the licence to a notice that
does not name it. The LGLN's reads
`© GeoBasis-DE/LGLN 2026, Daten geändert, CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)`.

## Support

<support@projektionisten.de>

<!-- legal:begin (generated) -->

[Imprint](https://www.projektionisten.de/impressum) · [Privacy policy](https://www.projektionisten.de/mcp/mcp-datenschutz) (German) · [Terms of use](https://www.projektionisten.de/mcp/mcp-nutzungsbedingungen) (German)

<!-- legal:end -->
