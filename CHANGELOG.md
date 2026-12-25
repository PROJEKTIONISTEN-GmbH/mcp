# Changelog

What changed about the tools of the two servers, newest first. One section per
server that moved, and the version number beside its name says what kind of
change it was:

- **major** — a tool was removed or renamed, an argument was removed, an argument
  changed its type, or an argument became mandatory. A call that worked yesterday
  can stop working.
- **minor** — a tool or an optional argument was added, an argument is no
  longer mandatory, or an argument's type is now stated where the schema left it
  open. Nothing that worked stops.
- **patch** — only the wording changed.

The entries are generated from what the servers answer to `tools/list` and from
their registry listing (`server.json`), whose wording counts as a patch; what a
tool takes and returns in detail is in the `tools.md` beside it.

The first entry records a change made before this file existed, and therefore
carries the version the two servers were already published under. From the next
entry on, the number moves with the rule above.

## 2026-12-25 — TourismMCP 0.5.5

- description changed: `search_tourism`, `get_tourism_details`

## 2026-12-25 — TourismMCP 0.5.4

- arguments changed: `search_tourism`
- description changed: `search_tourism`

## 2026-12-24 — MobilityMCP 0.29.0

- added: `day_tour`

## 2026-12-24 — MobilityMCP 0.28.0

- added: `find_reachable_stops`, `find_round_trips`, `show_round_trips`

## 2026-12-20 — MobilityMCP 0.27.0

- arguments changed: `line_course`
- description changed: `resolve_location`, `line_course`

## 2026-12-20 — TourismMCP 0.5.3

- description changed: `resolve_location`

## 2026-12-19 — MobilityMCP 0.26.1

- arguments changed: `resolve_location`
- description changed: `search_place`, `resolve_location`

## 2026-12-19 — TourismMCP 0.5.2

- arguments changed: `resolve_location`, `search_tourism`
- description changed: `search_place`, `resolve_location`, `expand_kg_pois`

## 2026-12-19 — TourismMCP 0.5.1

- description changed: `search_tourism`

## 2026-12-19 — MobilityMCP 0.26.0

- arguments changed: `search_place`, `disruptions`, `link_datetime`
- description changed: `search_place`, `disruptions`, `link_datetime`

## 2026-12-19 — TourismMCP 0.5.0

- arguments changed: `search_place`, `search_tourism`, `link_datetime`
- description changed: `search_place`, `search_tourism`, `link_datetime`

## 2026-12-18 — MobilityMCP 0.25.0

- arguments changed: `suggest_tour`

## 2026-12-17 — TourismMCP 0.4.7

- description changed: `search_tourism`, `get_tourism_details`

## 2026-12-17 — MobilityMCP 0.24.1

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `resolve_location`, `connections`, `show_connections`, `show_connections_slim`

## 2026-12-17 — TourismMCP 0.4.6

- description changed: `resolve_location`

## 2026-12-11 — MobilityMCP 0.24.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`, `show_connections`, `show_connections_slim`

## 2026-12-10 — MobilityMCP 0.23.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`

## 2026-12-09 — MobilityMCP 0.22.0

- arguments changed: `connections`, `find_charging_stations`, `show_connections`, `show_connections_slim`
- description changed: `suggest_tour`, `find_charging_stations`

## 2026-12-08 — MobilityMCP 0.21.0

- arguments changed: `connections`, `suggest_tour`, `show_connections`, `show_connections_slim`
- description changed: `suggest_tour`

## 2026-12-08 — MobilityMCP 0.20.0

- added: `find_charging_stations`

## 2026-12-06 — MobilityMCP 0.19.1

- arguments changed: `suggest_tour`
- description changed: `suggest_tour`

## 2026-12-06 — MobilityMCP 0.19.0

- arguments changed: `suggest_tour`
- description changed: `suggest_tour`

## 2026-12-04 — MobilityMCP 0.18.6

- description changed: `departures`

## 2026-12-03 — MobilityMCP 0.18.5

- description changed: `connections`

## 2026-12-02 — MobilityMCP 0.18.4

- description changed: `disruptions`

## 2026-12-01 — TourismMCP 0.4.5

- arguments changed: `search_tourism`
- description changed: `search_tourism`

## 2026-12-01 — TourismMCP 0.4.4

- arguments changed: `search_tourism`
- description changed: `search_tourism`

## 2026-11-27 — MobilityMCP 0.18.3

- description changed: `connections`

## 2026-11-26 — MobilityMCP 0.18.2

- arguments changed: `connections`, `show_connections`, `show_connections_slim`

## 2026-11-25 — MobilityMCP 0.18.1

- description changed: `suggest_tour`

## 2026-11-24 — MobilityMCP 0.18.0

- added: `suggest_tour`

## 2026-11-24 — TourismMCP 0.4.3

- description changed: `search_tourism`

## 2026-11-23 — MobilityMCP 0.17.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`

## 2026-11-22 — TourismMCP 0.4.2

- description changed: `get_poi_details`

## 2026-11-21 — MobilityMCP 0.16.10

- description changed: `disruptions`

## 2026-11-21 — MobilityMCP 0.16.9

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`

## 2026-11-21 — TourismMCP 0.4.1

- arguments changed: `link_dynamic`

## 2026-11-21 — TourismMCP 0.4.0

- arguments changed: `get_poi_details`, `get_weather_forecast`
- description changed: `get_poi_details`, `get_weather_forecast`

## 2026-11-21 — TourismMCP 0.3.8

- arguments changed: `expand_kg_pois`
- description changed: `get_poi_details`, `expand_kg_pois`, `search_tourism`, `get_tourism_details`

## 2026-11-21 — MobilityMCP 0.16.8

- arguments changed: `nearby`, `connections`, `departures`, `link_datetime`, `show_connections`, `show_departures`, `show_connections_slim`
- description changed: `link_datetime`

## 2026-11-21 — TourismMCP 0.3.7

- arguments changed: `nearby`, `link_datetime`
- description changed: `link_datetime`

## 2026-11-20 — MobilityMCP 0.16.7

- arguments changed: `resolve_location`, `nearby`

## 2026-11-20 — TourismMCP 0.3.6

- arguments changed: `resolve_location`, `nearby`

## 2026-11-13 — MobilityMCP 0.16.6

- description changed: `connections`, `disruptions`
- listing changed: `description`

## 2026-11-12 — MobilityMCP 0.16.5

- arguments changed: `nearby`
- description changed: `resolve_location`, `nearby`, `connections`, `departures`

## 2026-11-12 — TourismMCP 0.3.5

- arguments changed: `nearby`
- description changed: `resolve_location`, `nearby`

## 2026-11-06 — MobilityMCP 0.16.4

- description changed: `departures`

## 2026-11-05 — MobilityMCP 0.16.3

- description changed: `connections`, `departures`

## 2026-11-05 — MobilityMCP 0.16.2

- arguments changed: `connections`, `departures`, `show_connections`, `show_departures`, `show_connections_slim`
- description changed: `connections`, `departures`

## 2026-11-05 — MobilityMCP 0.16.1

- arguments changed: `search_place`, `reverse_geocode`
- description changed: `search_place`, `reverse_geocode`

## 2026-11-05 — TourismMCP 0.3.4

- arguments changed: `search_place`, `reverse_geocode`
- description changed: `search_place`, `reverse_geocode`

## 2026-11-03 — TourismMCP 0.3.3

- description changed: `search_tourism`

## 2026-11-03 — MobilityMCP 0.16.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`

## 2026-10-31 — MobilityMCP 0.15.2

- description changed: `connections`

## 2026-10-30 — MobilityMCP 0.15.1

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`

## 2026-10-30 — TourismMCP 0.3.2

- description changed: `search_tourism`, `get_tourism_details`

## 2026-10-30 — TourismMCP 0.3.1

- arguments changed: `search_tourism`
- description changed: `search_tourism`, `get_tourism_details`

## 2026-10-30 — TourismMCP 0.3.0

- arguments changed: `search_tourism`, `get_tourism_details`
- description changed: `search_tourism`, `get_tourism_details`

## 2026-10-30 — TourismMCP 0.2.3

- arguments changed: `get_tourism_details`
- description changed: `search_tourism`, `get_tourism_details`

## 2026-10-29 — TourismMCP 0.2.2

- arguments changed: `search_tourism`
- description changed: `search_tourism`, `get_tourism_details`

## 2026-10-29 — TourismMCP 0.2.1

- arguments changed: `search_tourism`
- description changed: `search_tourism`, `get_tourism_details`

## 2026-10-29 — TourismMCP 0.2.0

- arguments changed: `search_tourism`
- description changed: `search_tourism`, `get_tourism_details`

## 2026-10-28 — TourismMCP 0.1.11

- arguments changed: `get_tide`
- description changed: `get_tide`

## 2026-10-27 — MobilityMCP 0.15.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`, `show_connections`, `show_connections_slim`

## 2026-10-26 — MobilityMCP 0.14.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`, `show_connections`, `show_connections_slim`

## 2026-10-26 — MobilityMCP 0.13.2

- description changed: `connections`, `show_connections`, `show_connections_slim`

## 2026-10-24 — MobilityMCP 0.13.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`

## 2026-10-23 — TourismMCP 0.1.10

- arguments changed: `expand_kg_pois`
- description changed: `expand_kg_pois`

## 2026-10-20 — MobilityMCP 0.12.1

- arguments changed: `connections`, `departures`, `show_connections`, `show_departures`, `show_connections_slim`
- description changed: `connections`, `departures`

## 2026-10-19 — MobilityMCP 0.12.0

- arguments changed: `connections`, `departures`, `show_connections`, `show_departures`, `show_connections_slim`
- description changed: `resolve_location`, `connections`, `departures`

## 2026-10-19 — TourismMCP 0.1.9

- description changed: `resolve_location`

## 2026-10-18 — MobilityMCP 0.11.5

- arguments changed: `nearby`
- description changed: `nearby`

## 2026-10-18 — TourismMCP 0.1.8

- arguments changed: `nearby`
- description changed: `nearby`

## 2026-10-18 — MobilityMCP 0.11.4

- arguments changed: `connections`, `departures`, `show_connections`, `show_departures`, `show_connections_slim`
- description changed: `connections`, `disruptions`

## 2026-10-17 — MobilityMCP 0.11.3

- arguments changed: `connections`, `departures`, `show_connections`, `show_departures`, `show_connections_slim`

## 2026-10-15 — MobilityMCP 0.11.2

- description changed: `search_place`

## 2026-10-15 — TourismMCP 0.1.7

- description changed: `search_place`

## 2026-10-15 — MobilityMCP 0.11.1

- arguments changed: `search_place`

## 2026-10-15 — TourismMCP 0.1.6

- arguments changed: `search_place`, `search_tourism`, `get_tide`
- description changed: `search_tourism`, `get_tide`

## 2026-10-15 — MobilityMCP 0.11.0

- arguments changed: `departures`, `show_departures`
- description changed: `departures`

## 2026-10-15 — MobilityMCP 0.10.0

- arguments changed: `departures`, `show_departures`
- description changed: `departures`

## 2026-10-11 — MobilityMCP 0.9.3

- description changed: `resolve_location`

## 2026-10-11 — TourismMCP 0.1.5

- description changed: `resolve_location`

## 2026-10-11 — MobilityMCP 0.9.2

- description changed: `disruptions`

## 2026-10-11 — MobilityMCP 0.9.1

- description changed: `connections`, `disruptions`

## 2026-10-10 — MobilityMCP 0.9.0

- arguments changed: `connections`, `departures`, `show_connections`, `show_departures`, `show_connections_slim`
- description changed: `connections`, `disruptions`
- listing changed: `description`

## 2026-10-10 — MobilityMCP 0.8.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`

## 2026-10-07 — MobilityMCP 0.7.1

- arguments changed: `connections`, `show_connections`, `show_connections_slim`

## 2026-10-07 — TourismMCP 0.1.4

- description changed: `search_tourism`, `get_tourism_details`

## 2026-10-03 — MobilityMCP 0.7.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`

## 2026-10-01 — MobilityMCP 0.6.1

- description changed: `connections`, `departures`, `disruptions`, `line_course`

## 2026-10-01 — TourismMCP 0.1.3

- description changed: `get_poi_details`, `expand_kg_pois`, `search_tourism`, `get_tourism_details`, `get_current_weather`, `get_weather_forecast`, `get_tide`

## 2026-10-01 — MobilityMCP 0.6.0

- arguments changed: `departures`, `show_departures`
- description changed: `departures`

## 2026-10-01 — MobilityMCP 0.5.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`

## 2026-09-30 — MobilityMCP 0.4.0

- arguments changed: `connections`, `show_connections`, `show_connections_slim`
- description changed: `connections`

## 2026-09-23 — MobilityMCP 0.3.1

- listing changed: `description`

## 2026-09-23 — TourismMCP 0.1.2

- listing changed: `description`

## 2026-09-22 — TourismMCP 0.1.1

- description changed: `get_poi_details`, `expand_kg_pois`, `search_tourism`, `get_current_weather`, `get_weather_forecast`, `get_tide`, `link_datetime`

## 2026-09-21 — MobilityMCP 0.3.0

- added: `show_connections`, `show_departures`, `show_connections_slim`

## 2026-09-17 — MobilityMCP 0.1.0

- removed: `show_connections`, `show_departures`, `show_connections_slim`

## 2026-09-16 — MobilityMCP 0.1.0

- arguments changed: `search_place`, `reverse_geocode`

## 2026-09-16 — TourismMCP 0.1.0

- removed: `get_current_air_quality`, `get_air_quality_forecast`
- arguments changed: `search_place`, `reverse_geocode`, `search_tourism`, `get_tourism_details`
- description changed: `get_poi_details`, `expand_kg_pois`, `search_tourism`, `get_tourism_details`, `get_current_weather`
