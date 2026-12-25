# MobilityMCP — tools

<!-- tools:begin (generated from the server's tools/list) -->

Generated from the `tools/list` of `https://ai.projektionisten.eu/mmcp` — 19 tools.

Every description below is the one the server sends; it is what your agent reads before it picks a tool. The tool descriptions are German, because the data they answer with is.

## Stadt oder Region suchen — `search_place`

*read-only · not destructive · answers from live outside data*

Löst den NAMEN einer Stadt, Region oder eines Bezirks in Koordinaten und OSM-Ids auf — der erste Schritt, wenn ein GEBIET verortet werden muss („was kann ich in <REGION> unternehmen", „wie ist das Wetter in <CITY>"). **Für eine HALTESTELLE ist dieses Werkzeug fast immer falsch**: es kennt Gebiete, keine Bahnsteige — auf einen Bahnhofs-Namen antwortet es mit keinem Ort, und die Id, die es liefert, ist eine OSM-Id und keine fahrbare Halte-Id. **Trägt die Anfrage `Bahnhof`, `Hauptbahnhof`, `Hbf` oder `Bf`, gehört sie an die Ortsauflösung** — „Köln Hauptbahnhof" und „Hannover Bahnhof" also dorthin: hier antworten beide mit einer leeren Liste. Dasselbe für Adresse und POI — alles, was Start, Ziel oder Abfahrtsort einer Fahrt sein kann; eine Stadt als Fahrt-Endpunkt („von Hannover nach Celle") ebenfalls. Koordinate → Name: `reverse_geocode`; Umgebung einer Koordinate: `nearby`. Trägt kein Gebiet den Namen, antworten See, Heide, Park oder Sehenswürdigkeit dieses Namens (`place_type` `Landmark`, Art in `category`). **Pflicht**: `name`. **Optional**: `lat`/`lon` (Standort des Nutzers: Namensvettern vom nächsten an), `lang` (derzeit ohne Wirkung). **`score`**: 1 = derselbe Name, ab 0,5 als ganzes Wort; liegt der erste Treffer darunter, trägt er den Namen nicht (Namensvetter, oder der Ort unter eigenem Namen: „Luxemburg" → `Luxembourg`) — Koordinate prüfen, sonst Ortsauflösung. **`lies_in`**: Gemeinde, Kreis, Land darüber — daran Namensvettern unterscheiden; bleibt offen, welcher gemeint ist, nachfragen. **Anleitung**: `get_usage_guide` mit `tool='search_place'`. **Anti-Fab**: nur die zurückgegebenen Namen und Ids nutzen, keine Bauch-Geographie.

| Argument | Required | Type | Description |
|---|---|---|---|
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `lang` | no | string | Optional ISO language code (e.g. "de", "en"). Currently without effect: the places are named as the map names them, whatever is asked for. Kept in the signature so a multilingual answer needs no new argument. |
| `lat` | no | number | Optional latitude (WGS-84) of the user's location, with `lon`: the places of a name several share are ranked from there, the nearest first. Without it they are ranked from Hannover. |
| `lon` | no | number | Optional longitude (WGS-84) of the user's location, with `lat`. |
| `name` | yes | string | Name of the area to search for, matched against the places of the map behind this endpoint, countries down to parts of towns (e.g. "Hannover", "Linden", "Wangerland"). Where no area bears the name, the lakes, heaths, parks and sights of the map that do answer (`place_type` "Landmark"). |

## Ort auflösen — `resolve_location`

*read-only · not destructive · answers from live outside data*

Löst Freitext in die Id auf, mit der gefahren wird — die Haltestelle, die Adresse oder den POI hinter „von <X> nach <Y>", „erzähl mir was über <POI>". Wo Routing, Abfahrtstafel oder POI-Steckbrief eine Id brauchen, steht es davor — auch wenn der Nutzer die Stadt dazu nennt („Hauptbahnhof Hannover"). Ein GEBIET (Stadt/Region) verortet `search_place`. **Pflicht**: `query` — nur der Name: `'Kelsterbach Bahnhof'`, NICHT `'für Kelsterbach Bahnhof'`. Wegzulassen sind `für`, `vom`, `von`, `nach`, `bis`; ein führendes `am`/`an`/`in`/`zur`/`auf` bleibt („Am Wehrhahn"). **Optional**: `lat`/`lon` (rankt von dort), `limit`, `node_types` (`'stop'`/`'address'`/`'poi'`/`'any'`, mehrere mit Komma in EINEM String; eine andere Art ist ein Argument-Fehler), `city_station` (Query = ganze Stadt → deren (Haupt-)Bahnhof). **Art-Wort in `node_types`, nicht in den Namen**: „Haltestelle X" → `'stop'`, „Adresse X" → `'address'`, „POI X"/„Sehenswürdigkeit X" → `'poi'`, `query` je ohne das Wort. **A→B: zweimal rufen**, das Ziel einer Fahrt mit dem Punkt des Starts in `lat`/`lon`, umgekehrt auch. Jeder Treffer nennt `type`, `location` (seine Mitte) und in `ids` die `main`-Id: ins Routing geht sie als `origin_id`/`destination_id`, `type` als `origin_type`/`destination_type`, auch bei `address` und `poi`. Eine DH-Id hat nur ein `stop`, nie eine erfinden. Ein `stop` nennt in `modes`, was dort hält (`['tram','bus']`) — so ist „die Stadtbahn-Haltestelle" unter Namensvettern zu erkennen —, in `accessibility`, ob er stufenfrei ist. `served: false`: laut Fahrplan nicht bedient; als Start/Ziel geht er, mit dem Fußweg zum nächsten bedienten Halt; sag das. Nennt `name` den Ort in der Sprache der Frage, steht der Name vor Ort in `localName`. **Anleitung**: `get_usage_guide`. **Anti-Fab**: nur die Treffer aus dem Output dieses Aufrufs verwenden.

| Argument | Required | Type | Description |
|---|---|---|---|
| `city_station` | no | boolean | When `Some(true)` AND the query is a whole CITY, resolve it to the city's (Haupt-)Bahnhof stop and return ONLY that stop (so „von Hannover nach Celle" routes Bahnhof→Bahnhof). Forwarded to mobility-middleware as `cityStation=true`. A no-op for non-city queries. The orchestrator routing-floor sets this deterministically per endpoint; the model never has to. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `lat` | no | number | Optional latitude (WGS-84) of a point to rank from, with `lon`: of places alike in name the nearest first. For the destination of a journey the start's point, for its start the destination's, else the user's. |
| `limit` | no | integer | Maximum number of results. Defaults to 5 if omitted. |
| `lon` | no | number | Optional longitude of that point, with `lat`. |
| `node_types` | no | string | Which kinds of place to resolve to: `"stop"`, `"address"`, `"poi"` or `"any"`. Several combine in ONE comma-separated string — `"stop,poi"`; an array of the same tokens is read as that string. A kind outside the four is an argument error, not a dropped filter — the shared-mobility kinds among them: a rental station and a taxi rank are not in the place index this searches, they are answered by the radius search `nearby`. Forwarded to mobility-middleware as `journey_node_types`. `"poi"` alone also asks the backend for its tourism filter, which drops POIs whose name opens with an everyday kind (Kindergarten, Apotheke, Schule, …) — use this for tourism queries; `"stop,poi"` asks without it. Nennt der Nutzer die Art selbst, gehört sie hierher statt in `query`: "Haltestelle X" → `"stop"`, "Adresse X" → `"address"`, "POI X"/"Sehenswürdigkeit X" → `"poi"` (und `query` dann ohne das Art-Wort). |
| `query` | yes | string | Free-text query, e.g. "Hauptbahnhof Hannover" or "Linden Markt". Nur der reine Orts-/Haltename — ohne das Wort, das ihn im Satz ankündigt: `"Kelsterbach Bahnhof"`, nicht `"für Kelsterbach Bahnhof"`. Ein führendes `am`/`an`/`in`/`zur`/`auf` bleibt dagegen stehen, weil echte Haltestellen so heißen ("Am Wehrhahn", "In der Au"). |

## Umgebung einer Koordinate — `nearby`

*read-only · not destructive · answers from live outside data*

Findet Haltestellen, POIs und Adressen im Radius um eine KOORDINATE (Schwerpunkt Hannover/Niedersachsen) — „was ist in der Nähe von <lat,lon>", „welche Haltestellen liegen um diesen Punkt". Liegt nur ein Name vor, kommt erst eine Auflösung: `search_place` für eine Stadt oder Region, sonst die Ortsauflösung. **Pflicht**: `latitude`, `longitude`, `radius_m`. **Optional**: `limit` (Default 10); `node_types` — EIN String, mehrere Arten mit Komma: `'stop'`, `'address'`, `'poi'`, die Sharing-Angebote `'bike_rental'`, `'scooter_rental'`, `'car_sharing'`, `'taxi_stand'`, die Abstellanlagen `'park_and_ride'`, `'bike_and_ride'`, in Südtirol Ladesäulen `'charging_station'`, oder `'any'` (`'stop,bike_rental'`); `include_mots` (legt die bedienenden Linien über die Haltestellen-Treffer); `only_available` (nur Sharing-Treffer, die gerade als frei gemeldet sind, und Ladesäulen, die einen als frei gemeldeten Ladepunkt haben — UNBEKANNTE Verfügbarkeit gilt nicht als frei). **Format**: kompakter Einrück-Text (TOON), kein JSON. **Anleitung**: `get_usage_guide` mit `tool='nearby'` — die Werte im Einzelnen, was `'any'` nicht abdeckt, und was ein Treffer trägt (`category`, `modality`, `parking`, `charging`, `contactInfo`; ein Halt in `accessibility`, ob er stufenfrei ist). **Anti-Fab**: nur die zurückgegebenen Namen, Typen, Distanzen und Verfügbarkeiten nennen; fehlt ein Feld, war es in der Quelle nicht getaggt — Öffnungszeiten und Preise stehen hier NICHT.

| Argument | Required | Type | Description |
|---|---|---|---|
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `include_mots` | no | boolean | `true` overlays the serving transit lines on stop results. Default `false`, which keeps the answer small. |
| `latitude` | yes | number | Latitude in WGS-84 decimal degrees. |
| `limit` | no | integer | Maximum number of results, at least 1. Default 10, values above 50 are served as 50. |
| `longitude` | yes | number | Longitude in WGS-84 decimal degrees. |
| `node_types` | no | string | Which kinds of place to answer with: the places the graph holds — `"stop"`, `"address"`, `"poi"` — plus the shared-mobility offers `"bike_rental"`, `"scooter_rental"`, `"car_sharing"` and `"taxi_stand"`, plus the places to leave a vehicle of one's own, `"park_and_ride"` and `"bike_and_ride"`, plus — in South Tyrol — the charging stations `"charging_station"`, or `"any"` for all of them. Several combine in ONE comma-separated string — `"stop,bike_rental"`; an array of the same tokens is read as that string. A kind outside the eleven is an argument error, not a dropped filter. `"poi"` alone also asks the backend for its tourism filter, which drops POIs whose name opens with an everyday kind (Kindergarten, Apotheke, …); `"stop,poi"` asks without it. Omit (or `"any"`) for the mixed default, in which each requested kind gets its share of `limit` and the shared-mobility offers share one between them. The two park-and-ride kinds and the charging stations are the exceptions `"any"` does NOT cover — ask for them by name; for the parking sites with a `radius_m` of a few kilometres, because they are sparse. |
| `only_available` | no | boolean | Set to `true` for „wo kann ich JETZT eines nehmen": of the shared-mobility offers, only those whose live feed reports at least one vehicle ready to be taken are answered with — and of the charging stations those with a point reported free. A place whose availability is unknown is NOT returned then, and neither is a taxi rank, which has no feed to report one. Omit (or `false`) to list every place in range. The other kinds — `"stop"`, `"address"`, `"poi"`, `"park_and_ride"`, `"bike_and_ride"` — are unaffected either way. |
| `radius_m` | yes | number | Search radius in metres, more than 0. |

## Koordinate benennen — `reverse_geocode`

*read-only · not destructive · answers from live outside data*

Benennt, was an einer KOORDINATE liegt — die Orte, in denen sie liegt („was liegt bei <lat,lon>"), mit `level` eine bestimmte Ebene davon, mit `level='street'` die nächste Adresse oder Straße (der Lookup für eine GPS-Startposition). **Abgrenzung**: den Weg zurück (Name → Koordinate und OSM-Ids) geht `search_place`, die fahrbare Halte-Id liefert die Ortsauflösung, und `nearby` listet auf, was UM eine Koordinate liegt, statt den Punkt selbst zu benennen. **Pflicht**: `lat` und `lon` — geschrieben auch `latitude`/`longitude`, so wie `nearby` die Koordinate nimmt; je Aufruf nur eine der beiden Schreibweisen. **Optional**: `radius_m` (Reichweite der nächsten Adresse in METERN, Default 500, höchstens 5000; ein Ort, IN dem die Koordinate liegt, hat Abstand 0 und ist immer dabei), `limit` (Höchstzahl Treffer, Default 10, Maximum 50) und `level` — `'place'` (Default: alle Orte an der Koordinate, kleinster zuerst), `'city'` (die Stadt/Gemeinde), `'suburb'` (der Stadt- oder Ortsteil) oder `'street'`. Kennt die Karte die gewünschte Ebene hier nicht, antwortet die nächst-gröbere, erkennbar am `place_type`; ein unbekannter Wert wirkt wie `'place'`. **Anleitung**: `get_usage_guide` mit `tool='reverse_geocode'`. **Anti-Fab**: nur die zurückgegebenen Orts- und Straßen-Namen verwenden, einschließlich der Hausnummer aus der Karte — nie eine erfinden.

| Argument | Required | Type | Description |
|---|---|---|---|
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `lat` | yes | number | Latitude of the coordinate to reverse-geocode. Also accepted spelled `latitude`, the way the vicinity search takes it — one of the two spellings per call. |
| `level` | no | string | Optional resolution level. `"place"` (default) answers with the places the coordinate lies in, the smallest first (part of a town → town → county → state); `"city"` with the town/municipality it lies in; `"suburb"` with the part of the town; `"street"` with the nearest ADDRESS or STREET, with its house number where the map knows one there — the level needed to label a real GPS start position. Where the map has no place at the requested level, the next coarser one answers, recognisable by its `place_type`. Any other / omitted value behaves as `"place"`. |
| `limit` | no | integer | Optional maximum number of hits, the smallest place first. Default 10, upper bound 50; a larger value is served as 50 and `0` as the default. Applies to every level and with or without `radius_m`. |
| `lon` | yes | number | Longitude of the coordinate to reverse-geocode. Also accepted spelled `longitude`, the way the vicinity search takes it — one of the two spellings per call. |
| `radius_m` | no | number | Optional radius in METRES: how far the nearest address may lie, for the `street` level and the part of a town read off it. 500 when omitted, at most 5000. A place the coordinate LIES INSIDE is at distance 0 and is answered whatever the radius. |

## Verbindung suchen — `connections`

*read-only · not destructive · answers from live outside data*

Plant ÖPNV-Verbindungen von A nach B in Deutschland und ringsum (Österreich, Schweiz, Südtirol, Benelux, Skandinavien, Polen, Tschechien; Echtzeit je nach Quelle), Fernrouten eingeschlossen — **als Daten, für Ergebnisse, die du weiterverarbeitest**. Steht `show_connections` in deinem Werkzeug-Satz, ist das der Vordereingang für die Frage eines Menschen. Für „wie komme ich von X nach Y" kommt die Auskunft aus diesen Werkzeugen. **Pflicht sind BEIDE Endpunkte**: `origin_id` UND `destination_id`, je mit Typ (`origin_type`/`destination_type`; ebenso ein Zwischenhalt). Ein aufgelöster Ort geht mit Id und Typ hinein, Koordinaten (`origin_lat`+`origin_lon`, `destination_lat`+`destination_lon`) nur für einen Punkt ohne Id: über die Id erreicht der Dienst Start und Ziel an einer Fläche (See, Park, Bahnhof) am Zugang, die Koordinate eines Treffers ist seine Mitte. Ein NAME in einem Id-Feld ist ein Argument-Fehler. **Optional**: `time` (ohne Versatz MEZ/MESZ), `is_arrival_time`; `via_id`+`via_type` bzw. `via_lat`+`via_lon`, oder bis zu vier `vias` (`through`/`stopover`); `not_via`, `no_change_at`; je Ende `access_modes`/`egress_modes` (`only`/`prefer`); `cancelled` (`include`/`mark`); die hart einschränkenden Filter `modes`, `only_lines`/`exclude_lines`, `submodes_allow`/`submodes_deny`, `max_transfers`, `max_walk_minutes`/`max_walk_meters`, `max_walk_from_origin`/`max_walk_to_destination` (1–5000 m), `walk_speed`, `accessibility_profile` (stufenfrei `WheelchairRobust`/`WalkerComfort`/`PramComfort`, dazu `accessibility_unknown`: `refuse`/`admit`; Fußweg-Hinweise in `walkNotes`, auch mit `VisuallyImpaired`), `include_rental_bike`, `bike_carriage` (`true`/`allow_unknown`), `prefer_flat`, `mobility_profile`, `taxi_pickup` (`door`/`rank`); `verbosity`, `limit`, `render_payload`. **Zeiten**: `departs`/`arrives` an Verbindung und Abschnitt, Ortszeit (Echtzeit: `departsExpected`/`arrivesExpected`); beginnt sie zu Fuß, steht die erste Fahrt in `firstRide`. **Höhenmeter**: nur Fuß-/Rad-Abschnitte tragen `ascentInMeters`/`descentInMeters`. **Durchbindung**: `staySeated: true` an einem Abschnitt heißt, der Fahrgast bleibt aus dem vorigen sitzen — kein Umstieg, also auch keinen zählen. Fehlt das Feld, ist nichts gesagt; nie selbst herleiten. **Flug**: `mot.type` `air`, Linie = Flugnummer, Halte = Flughäfen; ohne Flüge `submodes_deny: ['flug']`. **Bestellung**: eine Fahrt nur auf Bestellung trägt `booking` (wer, bis wann, wie) — Frist und Weg mit ihr nennen; „Ruftaxi" nur bei `Pflicht`. **Rad-Tempo** einer Radfahrt, und damit die Dauer: `cycling_profile` `family` (kleine Kinder) oder `ebike` (Pedelec), sonst weglassen (`normal`); ein genanntes Tempo als `cycling_speed` (m/s). **Schnellerer Radweg**: `bike~2` (`quickerWay`, `quickerBySeconds` = gesparte Sekunden) über verkehrsreichere Straßen steht hinter der ruhigeren Fahrt; die ruhigere zuerst nennen. **Preis ohne Fahrradkarte**: bei `priceWithoutBikeTicket` zählt der Preis die Fahrradkarte nicht; nie „inklusive Fahrrad". **Fahrradmitnahme**: Geht es um ein Rad, sprich je Abschnitt `bikeCarriageConditions` aus (Bedingungen des Verbunds zur Abfahrtszeit); `bikesAllowed`/`bikeCarriageNote` sind nur die Grundregel, `bikeCarriageCoverage` die Wissensgrenze. **Barrierefreiheit je Halt**: `accessibilityBoarding`/`accessibilityAlighting` am Ein-/Ausstiegs-Halt einer Fahrt gelten nur dort, nie für Zwischenhalte, andere Fahrten oder die ganze Verbindung; `accessibility` sagt, ob der Halt selbst stufenfrei ist. **Unbekannt**: `unknown` dort bzw. in `bikeCarriage` ist weder barrierefrei noch Rad erlaubt. **Genannter Wunsch**: Nennt jemand, was ihn stört ("nicht in der Innenstadt parken"), hol die Option, die das löst, als EIGENEN Aufruf (`mobility_profile`) und empfiehl sie aus ihrem Nutzen — mit dem Nachteil, den die Antwort ihr gibt. **Carsharing nur auf Wunsch** (Carsharing, Leihauto, stadtmobil, Stadtflitzer): dann `car:sharing` in `access_modes` (zum ersten Halt) bzw. `egress_modes` (vom letzten); ein Stationsauto nur hin und zurück, mit `stay_minutes` (Aufenthalt am Ziel) neben `car:sharing` — ohne ihn erscheint es nicht; den Rückweg sagt `roundTrip`. **Umstiege nur auf Wunsch**: `change_reliability: true` nur bei Fragen nach sicheren Umstiegen, Puffer, „was, wenn der Zug zu spät ist" (ja: „mit sicherem Umstieg"; nein: „A nach B um 16:30", „wie oft umsteigen?" — die Zahl der Umstiege sagt jede Antwort); dann sagt `change` am Abschnitt, wie oft der Umstieg klappt, `reliability` das Risiko der Verbindung. `max_miss_risk` (Anteil 0–1, `0.1` = 10 %) fragt das ebenso ab und stellt neben eine Verbindung darüber die verlässlichere Alternative. **Schattiger Weg nur auf Wunsch** (`shade`): für einen Tag ohne Vorhersage oder ein genanntes Wetter dazu `shade_air_temperature` + `shade_cloud_cover` (Simulation); mit `prefer` nennt ein Fußweg in `cool_places` Trinkwasser und offene Orte am Weg, ihre Quellen in `attribution`; Straßenseiten in `walkNotes` in Gehrichtung. **Nicht umgesetzt**: was `not_considered` nennt, blieb unberücksichtigt — nie als erfüllt ausgeben; `broken_journeys` fahren nicht. **Namen** in `lang` (Vorgabe `'de'`), der Name vor Ort daneben in `localName` — „Meran (Merano)". **Anleitung**: `get_usage_guide` mit `tool='connections'` — lies sie, bevor du filterst. **Anti-Fab**: Linien, Zeiten, Halte, Anlagen, Gleise und Umstiegs-Chancen ausschließlich aus dem Output dieses Aufrufs.

| Argument | Required | Type | Description |
|---|---|---|---|
| `access_modes` | no | array | Weg zur ersten Haltestelle: Einträge `fahrzeug[:own\|sharing][:only\|prefer]`, Fahrzeug `walk`, `bike`, `scooter`, `car`, `taxi`; `own`/`sharing` eigenes/geliehenes (sonst gleich wessen); `only` nur damit, `prefer` (Default) neben dem Fußweg. |
| `accessibility_profile` | no | string | Mobility profile by name: `"Standard"` (default), `"WheelchairRobust"`, `"WalkerComfort"`, `"PramComfort"`, `"VisuallyImpaired"` or `"IndividualComfort"`. Each bundles its accessibility constraints and walk speed; another name is an argument error. Where the step-free three (wheelchair, walker, pram) find no stated step-free ride, `accessibility_routing` says what the journeys beside it are; these three and `VisuallyImpaired` note on a walk what the map knows (`additionalInfos.walkNotes`). What each profile constrains is in the usage guide. |
| `accessibility_unknown` | no | string | Nur mit `WheelchairRobust`/`WalkerComfort`/`PramComfort`: `refuse` nimmt nur als stufenfrei Ausgewiesenes, `admit` auch, worüber nichts bekannt ist. Weggelassen: siehe Anleitung. |
| `bike_carriage` | no | boolean \| string | Das Rad fährt auf jeder Fahrt mit: `true` nur auf Fahrten, die es bekanntlich mitnehmen, `'allow_unknown'` auch ohne Angabe. |
| `cancelled` | no | string | `exclude` (Default), `include` (dazu `broken_journeys` mit Grund) oder `mark` (dazu jeder Halt beurteilt und wo neu zu suchen ist). |
| `change_reliability` | no | boolean | `true` nur, wenn der Nutzer nach der Verlässlichkeit der Umstiege fragt: dann sagen `change` und `reliability`, wie oft die Umstiege klappten. Weggelassen: nichts davon, außer mit `max_miss_risk`. |
| `cycling_profile` | no | string | Wer auf dem Rad sitzt, und damit das Tempo der Rad-Abschnitte: `family` (mit kleinen Kindern), `normal` (Default, unverändert) oder `ebike` (Pedelec). Ein anderer Name ist ein Argument-Fehler. |
| `cycling_speed` | no | number | Rad-Tempo in Metern/Sekunde, 1 bis 12 — außerhalb ein Argument-Fehler. Überschreibt `cycling_profile`. Richtwerte: Familie ≈2.8, normal ≈5, Pedelec ≈6.5. |
| `destination_id` | no | string | Destination id. Same form as `origin_id`. |
| `destination_lat` | no | number | Breite des Ziels, mit `destination_lon`: nur für einen Punkt ohne Id. Ein aufgelöster Ort geht mit Id und Typ (`destination_id`, `destination_type`); sonst wie `origin_lat`. |
| `destination_lon` | no | number | Destination longitude. Goes with `destination_lat`. |
| `destination_type` | no | string | What `destination_id` is. Same values as `origin_type`. |
| `egress_modes` | no | array | Wie `access_modes`, für den Weg von der letzten Haltestelle. |
| `exclude_lines` | no | array | Line blacklist, same token form as `only_lines`. A journey is dropped if any transit leg uses one of them. |
| `extended` | no | boolean | `true` keeps the map data in the text: every stop's coordinate, every leg's polyline, and the whole stop sequence with them — for an application that DRAWS the route, at two to three times the answer. A chat client leaves it off. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `include_rental_bike` | no | boolean | `true` adds a rental-bike leg (park-and-bike / station rental). Equivalent to naming `"bike"` in `modes` together with a transit mode. |
| `is_arrival_time` | no | boolean | `true` reads `time` as the desired ARRIVAL time instead of the departure time. |
| `lang` | no | string | Die Sprache der Namen: `'de'` (Vorgabe), `'it'`, `'fr'`, auch mit Region (`'de-CH'`). |
| `limit` | no | integer | Maximum number of journeys, at least 1. Default 5, values above 15 are served as 15. |
| `max_miss_risk` | no | number | Ab welchem Risiko, einen Umstieg zu verpassen, eine verlässlichere Alternative daneben steht: ein Anteil von 0 bis 1 (`0.1` = 10 %), auch ohne `change_reliability`. Weggelassen: keine Alternative. |
| `max_transfers` | no | integer | Upper bound on interchanges: `0` = direct, up to `3`; another number is an argument error. Omit unless the user constrains transfers: the backend then derives the search depth from the trip's air-line distance and escalates it when the first attempt finds nothing, so omitting never loses a connection. |
| `max_walk_from_origin` | no | integer | Höchstens so weit zu Fuß vom Start zur ersten Haltestelle, Meter über die Straße: ganze Meter von 1 bis 5000; darüber gilt 5000, und `not_considered` sagt es. |
| `max_walk_meters` | no | integer | Cap on the summed walking DISTANCE in metres. Works like `max_walk_minutes`, on the metres walked. |
| `max_walk_minutes` | no | integer | Cap on the summed walking TIME in minutes, at least 1: every journey of the answer keeps to it. |
| `max_walk_to_destination` | no | integer | Wie `max_walk_from_origin`, von der letzten Haltestelle zum Ziel. |
| `mobility_profile` | no | string | How the first and the last mile may be covered, by name: `"transit"` (default — both ends on foot), `"transit_plus_sharing"` (a shared bike), `"door_to_door"` (being driven), `"park_and_ride"` or `"bike_and_ride"` (one's OWN car or bicycle, left where the transit leg starts). Another name is an argument error. It widens those two ends, restricts no ride and promises nothing. When to set which, and how it composes with `modes`, is in the usage guide. |
| `modes` | no | array | Transport-mode restriction, not a preference: nothing outside the list is planned. The footpath always stays allowed — the way to, from and between stops goes on foot — while `["foot"]` on its own plans no ride at all. Entries: `"bike"`, `"bike_rental"`, `"foot"`, `"car"`, `"taxi"`, `"scooter"`, `"transit"`, `"bus"`, `"tram"`, `"rail"`, `"subway"`, `"ferry"`, `"air"` (flights); several combine. An entry outside that list is an argument error, not a dropped filter. Omitted or empty = all standard transit modes, the ferry included, and a flight where one arrives sooner; `"transit"` = the same without flights. Set only when the user insists on a mode; the guide has the vocabulary and the traps. |
| `no_change_at` | no | array | Halt-Ids wie `origin_id`, an denen keine Verbindung umsteigt. |
| `not_via` | no | array | Halt-Ids wie `origin_id`, die keine Verbindung berührt. |
| `only_lines` | no | array | Line whitelist. Entries are line tokens as printed on the vehicle (`"6"`, `"U3"`); a journey is kept only if every transit leg uses one of them. |
| `origin_id` | no | string | Origin id: the resolver's `main` id as handed out — for a stop a DHID (`de:NNNNN:NNN`, `at:…`, `ch:…`, `it:…`) or a station id (`Parentch:1:sloid:3000`), else the address or POI id. Resolve the place first — a name here is an argument error. |
| `origin_lat` | no | number | Breite des Starts (WGS 84), mit `origin_lon`: nur für einen Punkt ohne Id. Ein aufgelöster Ort geht mit Id und Typ (`origin_id`, `origin_type`), seine Koordinate nur als der eine Versuch, wenn seine Id abgelehnt wird. |
| `origin_lon` | no | number | Origin longitude. Goes with `origin_lat`. |
| `origin_type` | no | string | What `origin_id` is: `"stop"` (default), `"address"` or `"poi"`. The backend resolves an address or a POI to its real name from the id. |
| `park_and_ride_charging` | no | boolean | `true`: das eigene Auto parkt nur an einem P+R-Platz mit Ladesäule in 150 m, an jedem Ende, an dem es fährt (`mobility_profile` `park_and_ride`, `car:own` in `access_modes`/`egress_modes`); die Fahrt dorthin nennt die Säulen und die Leistung je Stecker in `charging`. Ohne eigenes Auto: `not_considered`. |
| `park_and_ride_charging_min_power_kw` | no | number | Mindestleistung eines Steckers der Ladesäule am P+R-Platz in kW, ab 0; verlangt die Säule auch ohne `park_and_ride_charging`. |
| `prefer_flat` | no | boolean | `true` plant die hügel-ärmste statt der sonst gewählten Rad-Route: die Suche gewichtet die Steigung und nimmt dafür Umwege in Kauf, nur auf Rad-Abschnitten. Keine Zusage — ohne flachere Alternative kommt dieselbe Route; die Höhenmeter der Antwort sagen es. Wann setzen: die Anleitung. |
| `render_payload` | no | boolean | `true` appends the same journeys again as raw JSON, addressed to the user rather than to the model — the map geometry an application draws from. A chat client leaves this off: it is the whole answer twice. |
| `shade` | no | string | Schattigerer Weg: `prefer` wiegt auf Fußwegen an den Enden und Wegen allein einen Meter in der Sonne schwerer, an warmen Tagen mit direkter Sonne; `avoid` den sonnigen Weg an kalten Tagen, einen Meter im Schatten schwerer, bei direkter Sonne; `off` (Vorgabe) keins. Der Weg nennt es in `shade`. |
| `shade_air_temperature` | no | number | Wetter einer Simulation für `shade` statt der Vorhersage: Lufttemperatur in °C, −30 bis 50; nur mit `shade_cloud_cover` oder `shade_cloud_cover_percent`. |
| `shade_cloud_cover` | no | integer | Bewölkung der Simulation in Achteln, 0 (wolkenlos) bis 8 (bedeckt), zu `shade_air_temperature`. |
| `shade_cloud_cover_percent` | no | number | Statt `shade_cloud_cover`: die Bewölkung der Simulation in Prozent, 0 bis 100. |
| `stay_minutes` | no | integer | Aufenthalt am Ziel, 0–1440 Minuten: ein Leihfahrzeug mit fester Station fährt damit hin und zurück; ohne ihn keins. |
| `submodes_allow` | no | array | Fine submode whitelist — finer than `modes`, which only separates bus/tram/rail/subway. Entries: `"sbahn"`, `"regionalbahn"`, `"ice"`, `"ic"`, `"ir"`, `"nj"`, `"fernverkehr"`, `"stadtbahn"`, `"ubahn"`, `"bus"`, `"regionalbus"`, `"stadtbus"`, `"flug"` (flights). A journey is kept only if every transit leg matches one. |
| `submodes_deny` | no | array | Fine submode blacklist, same vocabulary as `submodes_allow`. A journey is dropped if any transit leg matches one. |
| `taxi_pickup` | no | string | Wo das Taxi die Fahrten trifft: `door` (Default, am Halt) oder `rank` (am Taxistand). |
| `time` | no | string | ISO 8601; without an offset local time in Berlin (`"2026-11-06T08:30"`). Omit to plan from now. Resolve a spoken time with the time tool rather than computing one. |
| `turn_by_turn` | no | string | Abbiegehinweise der Wege über die Straße EINER Verbindung: ihre `id` aus einer Antwort (Weg allein `walk`, `bike`, `car`). Nur wenn der Nutzer nach dem Weg selbst fragt; sonst keine. |
| `verbosity` | no | string | How much of each journey comes back: `"compact"` (default — everything an answer is cited from) or `"full"` (adds the stops in between). A third word is an argument error, not the default. |
| `via_id` | no | string | Intermediate stop the route must pass through („über X"), as an id in the same form as `origin_id`. The route is then planned A → via → B. |
| `via_lat` | no | number | Breite des Zwischenhalts, mit `via_lon`: nur für einen Punkt ohne Id. Ein aufgelöster Ort geht mit Id und Typ (`via_id`, `via_type`). |
| `via_lon` | no | number | Via longitude. Goes with `via_lat`. |
| `via_type` | no | string | What `via_id` is. Same values as `origin_type`. |
| `vias` | no | array | Zwischenhalte in Reiserichtung, höchstens 4, statt `via_id`/`via_lat`/`via_lon`: je `id`+`type` wie ein Endpunkt (`lat`+`lon` nur ohne Id), dazu `kind`, `stay_minutes`. |
| `walk_speed` | no | number | Walking speed of the foot legs in metres/second, between 0.3 and 3 m/s — outside that it is an argument error. Default ≈1.33, slow ≈0.7, brisk ≈2.0. Overrides the walk speed of `accessibility_profile`. |

## Abfahrtstafel lesen — `departures`

*read-only · not destructive · answers from live outside data*

Abfahrten oder Ankünfte für EINE Haltestelle — **als Daten, für Ergebnisse, die du weiterverarbeitest**. Steht `show_departures` in deinem Werkzeug-Satz, ist das der Vordereingang für die Frage eines Menschen. Für „wann fährt von X", „letzte Stadtbahn von X" kommt die Auskunft aus diesen Werkzeugen; für eine A→B-Frage aus `connections`. **Pflicht** ist eine konkrete Stop-`id` aus einer vorhergehenden Ortsauflösung (z.B. `'de:03241:57'`); ein Haltestellen-NAME in `id` ist ein Argument-Fehler, keine leere Tafel. **Optional**: `time` (ohne Versatz MEZ/MESZ) und `is_arrival_time`; `modes` (Flüge `['air']`, ohne sie `['transit']`); `direction` (Halt-Name, in dessen Richtung gefahren wird) bzw. für eine weiche Angabe `target_bearing` mit `bearing_tolerance`; `lines` (Linie oder Linie@Richtung, wie die Tafel sie an `mot.line.direction.ids` nennt); `arrival_departure`; ein Fenster `time_range_seconds` mit `last_of_window`; und für den Umfang `verbosity`, `limit` sowie `render_payload`. Für „letzte Bahn heute", „erste S-Bahn morgen" statt der Tafel `first_last`: je Linie und Richtung erste und letzte Fahrt des Tages (`time` wählt den Tag). Für „hat X einen Aufzug zur U-Bahn?" statt der Tafel `facilities`: Aufzüge, Rolltreppen, Rampen des Halts. `modes`, `lines` und `direction` schränken hart ein. **Eine leere Tafel ist keine Auskunft**: blieb sie mit `['tram']` („Straßenbahn") leer, mit `['tram','subway']` nachfassen — sonst ohne den Filter. **Bestellung**: eine Abfahrt nur auf Bestellung trägt `booking` (wer, bis wann, wie) — Frist und Weg mit ihr nennen; „Ruftaxi" nur bei `Pflicht`. **Barrierefreiheit**: ob der Halt stufenfrei ist, sagt `accessibility`. **Namen** in `lang` (Vorgabe `'de'`), der Name vor Ort daneben in `localName` — „Meran (Merano)". **Gesperrter Halt**: `cancelled` mit `cancellationReason` `callCancelled` oder `stopClosed` heißt „hält hier nicht“ (die Fahrt fährt durch), nicht „fällt aus“; die Meldung steht an der Abfahrt. `not_considered` sagt, warum Abfahrten fehlen, etwa `outside_source_timetable`: an dem Tag fehlen die Fahrten einer Quelle. **Anleitung**: `get_usage_guide` mit `tool='departures'` — erste und letzte Fahrt, Aufzüge, die Echtzeit-, Ausfall- und Zitier-Felder. **Anti-Fab**: Linien, Richtungen, Zeiten, Gleise, Verspätung, Ausfall und Aufzüge ausschließlich aus dem Output dieses Aufrufs.

| Argument | Required | Type | Description |
|---|---|---|---|
| `arrival_departure` | no | string | `"arrivals"` (when vehicles reach `id`) or `"departures"` (default) — a third value is an argument error. Wins over `is_arrival_time` when both are set. |
| `bearing_tolerance` | no | number | Angular tolerance in degrees for `target_bearing`, 0 to 180, only beside it. Default ±60°. |
| `direction` | no | string | Name of a stop the user wants to head TOWARD („Richtung Wettbergen") — not a routing destination. The board keeps only departures heading that way, whether the named stop is the terminus or a stop downstream of the queried one. Matching is case-insensitive and area-prefix-tolerant. |
| `extended` | no | boolean | `true` keeps the map data in the text: every stop's coordinate, the whole course of each run, and each departure's way (`pathOnMap`, `pathSource`, `additionalInfos.pathKind`) — for an application that DRAWS the board. It multiplies the answer. A chat client leaves it off. |
| `facilities` | no | string | Instead of the board, the stop's lifts, escalators and ramps („hat Kröpcke einen Aufzug zur U-Bahn?"): `"elevator"`, `"escalator"`, `"ramp"` or `"all"`; the guide has the fields. |
| `first_last` | no | boolean | `true` answers instead of the board, per line and direction, the first and the last ride of a day („letzte Bahn heute"): the day running now, or the calendar day of `time` in local time. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `id` | yes | string | Stop id to read the board of, as the resolver hands it out: a DHID (`"de:03241:57"`, `at:…`, `ch:…`, `it:…`) or a station id (`"Parentch:1:sloid:3000"`). Resolve the stop first — a name here is an argument error. |
| `is_arrival_time` | no | boolean | `true` reads `time` as an ARRIVAL time — the same as `arrival_departure = "arrivals"`. |
| `lang` | no | string | Die Sprache der Namen: `'de'` (Vorgabe), `'it'`, `'fr'`, auch mit Region (`'de-CH'`). |
| `last_of_window` | no | boolean | Which end of a `time_range_seconds` window to read: omitted or `false` the FIRST departures, `true` the LAST ones (the end-of-service question). An answer carrying `window_truncated: true` beside its board did NOT reach the window's end — its last entry is then not the last departure. Without a window it has no effect. |
| `limit` | no | integer | Maximum number of departures, at least 1. Default 5, values above 15 are served as 15. |
| `lines` | no | array | Only the departures of these lines, by the ids a board writes: the line alone (either direction) as at `mot.line.id`, or line@direction as at `mot.line.direction.ids` (`"de:VBN-VH:6002:_3@0"`); several combine. A line NUMBER (`"9"`) is no id — read the id off a board first. An entry that is no line is an argument error. |
| `modes` | no | array | Transport-mode filter; the board then shows nothing else. Entries: `"bus"`, `"tram"`, `"subway"`, `"train"`/`"rail"`, `"ferry"`, `"air"` (flights), `"transit"` (all of them but flights); several combine. Another entry — a street mode, a misspelling — is an argument error, not a dropped filter: a board lists scheduled services. Omitted or empty = all modes. A Stadtbahn or light-rail mention needs BOTH labels — `["tram","subway"]`: which of the two such a network carries depends on the dataset rather than on the vehicle. Set the filter only when the user really asks for a vehicle type; the guide has the rest of the vocabulary and the traps. |
| `render_payload` | no | boolean | `true` appends the same board again as raw JSON, addressed to the user rather than to the model — for an application that draws a departure board. A chat client leaves this off: it is the whole answer twice. |
| `target_bearing` | no | number | Target bearing in degrees, 0 to 360 (0=N, 90=E, 180=S, 270=W), for a SOFT direction („Richtung Norden", „Richtung Stadt") instead of a stop name. The board keeps only departures whose course lies within `bearing_tolerance` of it. Mutually exclusive with `direction`. |
| `time` | no | string | ISO 8601; without an offset local time in Berlin (`"2026-11-06T08:30"`). Omit for now. Resolve a spoken time with the time tool rather than computing one. |
| `time_range_seconds` | no | integer | Time WINDOW in seconds, at least 1, starting at `time`. Together with `last_of_window` it reads the last rides before the window ends: pick it so the window ENDS where the question does. The last ride of a day is `first_last`. Omit for a normal next-N lookup. |
| `verbosity` | no | string | How much of each departure comes back: `"compact"` (default — everything an answer is cited from) or `"full"` (adds the onward stops of the run, and with them the per-stop cancellation marker). A third word is an argument error, not the default. |

## Störungen abfragen — `disruptions`

*read-only · not destructive · answers from live outside data*

Aktuelle Störungen, Baustellen und Liniensperrungen im ÖPNV. Für „gibt es Störungen", „Ausfälle in X" ist dieses Werkzeug die Auskunft. **Datenlage — wichtig**: Ob eine leere Antwort von `disruptions` eine Entwarnung ist, sagt jede Antwort selbst (`coverage`, `coverage_regions`). Nur bei `covered_no_disruptions` heißt eine leere Liste „keine Störungen"; bei `covered_no_placed_disruptions`, `feed_incomplete_for_area`, `feed_stale_for_area`, `no_feed_for_area`, `area_unknown` und `feed_unavailable` ist sie keine Entwarnung. `feed_incomplete_for_area`: keine Meldung bekannt, die Quellen decken das Gebiet aber nicht vollständig ab. `covered_with_disruptions` trägt verortete Meldungen. (Verbindungen und Abfahrten sind davon nicht betroffen — die gelten für Deutschland, Österreich, die Schweiz, Südtirol und die anderen Länder ringsum, deren Fahrplan vorliegt.) **Keine Pflicht-Args** — ohne Filter kommen die aktiven Meldungen, gekappt auf `limit`. Optional: `line` (Liniennummer/-token, z.B. `'6'`, `'U3'`) und `stop` (Haltestellen-Name) verknüpfen UND; `area` (Stadt/Gemeinde) bestimmt das `coverage` und sortiert die unverorteten Meldungen — es unterdrückt sie nicht: die kommen getrennt in `unplaced` zurück, auch ohne `area`. `lat`/`lon` (Standort des Nutzers): ohne `area` die Meldungen der Gemeinde, in der er liegt. Nenne nur Filter, die der Nutzer wirklich nannte. **Format**: kompakter Einrück-Text (TOON), kein JSON; die Schreibweise steht in der Anleitung. **Anleitung**: `get_usage_guide` mit `tool='disruptions'` — `coverage_regions`, die beiden Listen, die Felder einer Meldung und woran eine gekappte Antwort zu erkennen ist. **Anti-Fab**: nur zurückgegebene Meldungen nennen; eine Meldung ohne betroffene Linie und ohne betroffenen Halt ist eine allgemeine Störung und wird keiner Linie zugeschrieben, eine Meldung aus `unplaced` keinem Ort.

| Argument | Required | Type | Description |
|---|---|---|---|
| `area` | no | string | Area or city name (`"Hannover"`). Matches the municipality the affected stops lie in, and decides the `coverage` the answer reports. It never suppresses a report: the ones it cannot place come back in `unplaced`. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `include_unplaced` | no | boolean | `false` leaves the `unplaced` list out of the answer (default `true`). It only shortens the answer — `coverage` still counts what was left out, so it never turns into an all-clear. |
| `lat` | no | number | Optional latitude (WGS-84) of the user's location, with `lon`: without an `area`, the reports are those of the municipality the location lies in. Beside an `area` it changes nothing. |
| `limit` | no | integer | Maximum number of disruptions, at least 1. Default 5, values above 15 are served as 15. It shortens the answer, it does not choose better entries — an answer that had to leave something out says so (`truncated` + `total`). |
| `line` | no | string | Line token as printed on the vehicle (`"6"`, `"169"`, `"U3"`). A disruption is kept only if it names that line — under one of its `affected_lines` or one of its `affected_line_refs`. |
| `lon` | no | number | Optional longitude (WGS-84) of the user's location, with `lat`. |
| `stop` | no | string | Stop name (`"Kröpcke"`). Case-insensitive substring match against the disruption's `affected_stops`. |

## Linienverlauf abfragen — `line_course`

*read-only · not destructive · answers from live outside data*

Linienverlauf: die Halte-Folge einer ÖPNV-LINIE und ihre gezeichnete Strecke für die Karte — „wo fährt die Y entlang", „welche X-Linien gibt es". Für Linien-Fragen ist dieses Werkzeug die Auskunft. **Pflicht ist EINES**: `query` — Name/Nummer, wie ein Mensch sie schreibt (`'Heide-Shuttle'`, `'HS 2'`); ODER `id` aus einer früheren Antwort = GENAU EINE Linie. Sonst frag nach. **Optional**: `area` — der Ort, in dem die Linie fährt (`'Hannover'`; Dutzende Linien heißen `'100'`); `lat`/`lon`, ein Punkt am Ort der Frage („die 10 in Hannover"), stellt die nahe Linie voran; `limit` (Default 8), `render_payload`, `format`. **Die Antwort**: je Fahrtrichtung ein Verlauf mit `headsign`, den `halts` als Namen und `pathOnMap` — der Strecke im Text, auf max. ~50 m vereinfacht; volle Auflösung: `render_payload: true`. **Mehrdeutig**: meint die Frage mehr Linien als eine Antwort ganz liest, kommt statt `lines` die Liste `candidates` (Nummer, Betreiber, Id) — ungezeichnet; dann den Ort erfragen oder mit `id` nachfassen. **Grenzen**: `geometryDegraded: true` heißt Luftlinien-Kette statt Straßenverlauf, `note` sagt es. Je Richtung EIN Fahrtmuster; ist `patternsTotal` größer, fährt sie üblicherweise so. `matchedTotal` über der Zahl der Linien heißt Ausschnitt. Unbekannter Ort: `note` sagt es, nichts wurde eingegrenzt. **Nicht dafür**: A→B (`connections`), Abfahrten (`departures`), Störungen (`disruptions`). **Anleitung**: `get_usage_guide` mit `tool='line_course'`. **Anti-Fab**: Linien, Halte, Reihenfolge, Strecke nur aus diesem Aufruf; findet sich keine, sag das.

| Argument | Required | Type | Description |
|---|---|---|---|
| `area` | no | string | The town or city the line runs in (`"Hannover"`), where the user named one — the other way to make a line number mean ONE line. Beside `query`; no effect beside `id`, which already means one line. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `id` | no | string | A line id out of an earlier answer (`"de:VBN-VH:6002:_3"`) — the one way to name exactly one line when a name means several. |
| `lat` | no | number | Latitude (WGS 84) of the place the question is about, with `lon`: of the lines a name means, the one with a halt nearest the point comes first. Beside `query`; no effect beside `id`. |
| `limit` | no | integer | Maximum number of lines, at least 1. Default 8, values above 15 are served as 15. Ignored beside `id`, which is one line. |
| `lon` | no | number | Longitude (WGS 84), with `lat`. |
| `query` | no | string | Line name or number, as written on the vehicle or in the timetable (`"Heide-Shuttle"`, `"HS 2"`, `"U3"`). Matched against the beginning of both, without case and without separators. |
| `render_payload` | no | boolean | `true` appends the whole answer again, addressed to the user rather than to the model: the halts with their coordinates, and every course's line at the resolution it was drawn at rather than the simplified `pathOnMap` the text carries. For an application that needs the exact line; a client that draws the answer's own `pathOnMap` leaves this off. |

## Touren vorschlagen — `suggest_tour`

*read-only · not destructive · answers from live outside data*

Tourenvorschlag überall in Deutschland, nicht in Österreich und der Schweiz: bis zu drei Touren durch die Sehenswürdigkeiten um den Start in einem Zeitrahmen, auf Wunsch verbunden: „was kann ich in vier Stunden in Goslar ansehen?". Schlägt die Orte vor; stehen sie schon fest, ist es eine Tagesroute. **Pflicht**: `start` — `id`/`type`/`name` aus der Ortsauflösung, `lat`/`lon` oder `place` aus einer früheren Antwort; `budget_minutes` (1–1440) oder `days`. **Optional**: `end` (ohne: Rundtour); `departure` (aus `link_datetime`); `distance_budget_m`; `preferences` (`nature`, `family`, `entertainment`, `culture`, `water`, `heritage`; `electric_car`: nur Unterkünfte mit Ladesäule in 300 m); `held`/`excluded` — Orte, die jede Tour besuchen muss / nicht darf; `alternatives` (1–3); `connect` — `only` oder `prefer` mit `walk`, `bike`, `transit`, `bus`, `tram`, `rail` …; `render_payload`, `format`. **Mehrere Tage** mit Übernachtung: `days` (2–7) statt `departure`/`budget_minutes`/`distance_budget_m`, je Tag `departure`, `budget_minutes`, `distance_budget_m` und `stay` — die Unterkunft des Abends wie `start` oder `"suggest"` (nur mit Bett); in eine andere Gegend mit Bus und Bahn nur über eine genannte Unterkunft. **Ändern** ohne Neuanfang: die Argumente aus `ask_again` der Antwort, dazu `change` (`hold`, `exclude`, `resuggest`; über Tage auch `hold_on`, `resuggest_stay`) und `suggestion` — die Tour aus `tours`, wie sie kam, jeder `transfer` (Kurzform der Fahrt) unverändert. **Die Antwort**: der Ort (`locality`); je Tour `places` (Ort, Rolle, Zeiten, Fußweg) mit `sources` (Quelle, Lizenz, Halter, Link), `sections`, `totals`; über Tage je Tag in `days` sein Ort, Gegend, Fahrt (`journey`), Orte und Unterkunft, mit `electric_car` ihre nächste Ladesäule (`charging`); mit `connect` je Abschnitt pünktlich, spät oder nicht verbunden, und die Verbindungen. **Anleitung**: `get_usage_guide` mit `tool='suggest_tour'`. **Anti-Fab**: Orte, Zeiten, Wege und Quellen nur aus dieser Antwort, jede Zeit aus `link_datetime`; nenne zu jedem Ort Quelle und Lizenz, und sag jeden Abschnitt, der spät oder nicht verbunden ist.

| Argument | Required | Type | Description |
|---|---|---|---|
| `alternatives` | no | integer | Wie viele verschiedene Touren, 1 bis 3 (Vorgabe 3); ohne Wirkung neben `change`. |
| `budget_minutes` | no | integer | Wie lange eine Tour eines Tags dauern darf, vom Start bis zur Ankunft am Ziel, Minuten (1–1440); Pflicht ohne `days`, nicht neben `days`. |
| `change` | no | object | Eine Änderung an `suggestion`, genau eine von `hold`, `exclude`, `resuggest`. |
| `connect` | no | object | Jede Tour zusätzlich verbinden, mit diesen Wünschen für jeden Abschnitt: `only` oder `prefer` (`walk`, `bike`, `transit`, `bus`, `tram`, `rail` …); `{}` verbindet, wie es geht. |
| `days` | no | array | Eine Reise über 2 bis 7 Tage statt einer Tour eines Tags: je Tag Aufbruch, Zeitrahmen und die Unterkunft des Abends; kein Ort wird zweimal besucht. |
| `departure` | no | string | Aufbruch am Start, ISO 8601 aus `link_datetime` (ohne Versatz: Berlin); ohne: jetzt. Bei einer Änderung die `departure` aus `ask_again`. Nicht neben `days`. |
| `distance_budget_m` | no | integer | Wie weit eine Tour eines Tags gehen darf, Meter; ohne: 10 000 unter drei Stunden, sonst 15 000. Nicht neben `days`. |
| `end` | no | object | Wo sie enden, wie `start`; ohne `end` eine Rundtour zurück zum Start. |
| `excluded` | no | array | Orte, die keine Tour besuchen darf, je `place` aus einer früheren Antwort. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `held` | no | array | Orte, die jede Tour besuchen muss, je `place` aus einer früheren Antwort. |
| `preferences` | no | array | Bevorzugte Kategorien: `nature`, `family`, `entertainment`, `culture`, `water`, `heritage`; dazu `electric_car` für eine Reise mit dem E-Auto: nur Unterkünfte mit Ladesäule in 300 m, jede nennt ihre nächste. |
| `render_payload` | no | boolean | `true` hängt die ganze Antwort der Auskunft an, an den Nutzer adressiert statt an das Modell: jeder Ort mit allen Datensätzen, und verbunden jede Verbindung mit ihrem Weg auf der Karte. |
| `start` | yes | object | Wo die Touren beginnen: ein Halt, POI oder eine Adresse aus der Ortsauflösung (`id`, `type`, `name`), eine Koordinate (`lat`, `lon`, `name`) oder ein Ort einer früheren Antwort (`place`). |
| `suggestion` | no | object | Die Tour, die `change` ändert: ein Eintrag von `tours` der Antwort, wie er kam, die `transfer` ihrer Tage (die Kurzform der Fahrt) unverändert. |

## Ladesäulen finden — `find_charging_stations`

*read-only · not destructive · answers from live outside data*

Öffentliche Ladesäulen für Elektroautos aus dem Ladesäulenregister der Bundesnetzagentur um einen Punkt in Deutschland, nicht in Österreich und der Schweiz, die nächste zuerst — „wo kann ich in der Nähe laden?", „Schnelllader bei <ORT>". Liegt nur ein Name vor, kommt erst die Ortsauflösung; ihre Treffer der Art `chargingStation` sind schon Stationen. **Pflicht ist EINES**: `latitude` und `longitude` ODER `id` einer Station aus einer früheren Antwort. **Optional**: `radius_m` (Meter, Vorgabe 1000, höchstens 10 000), `limit` (Vorgabe 10), `min_power_kw` (Mindestleistung eines Steckers), `plugs` (`'ccs'`, `'type2Socket'` …, mehrere mit Komma), `available` (`true`: nur mit jetzt freiem Ladepunkt), `format`. **Die Antwort**: je Station Name, Entfernung, Betreiber, Adresse, Ladepunkte, höchste Leistung, Stecker, Öffnungszeiten, wo das Register sie nennt, und `dataSource` — „Bundesnetzagentur.de (CC BY 4.0)", wo eine Station gezeigt wird, mitzunennen; dazu die Belegung (`occupancy`) mit Stand, Leistung und Preis der Ladepunkte und der Nennung ihrer Quelle. **Anleitung**: `get_usage_guide` mit `tool='find_charging_stations'`. **Anti-Fab**: nur zurückgegebene Stationen und Werte nennen; „frei" nur mit Stand aus `occupancy`, sonst „Belegung unbekannt"; eine leere Liste heißt: im Register keine.

| Argument | Required | Type | Description |
|---|---|---|---|
| `available` | no | boolean | `true`: nur Stationen mit einem Ladepunkt, den sein Betreiber jetzt frei meldet; eine Station, deren Belegung unbekannt ist, fehlt dann. Mit `min_power_kw` und `plugs` gelten Leistung und Stecker des freien Punkts, wie sein Betreiber sie nennt, die des Registers nur, wo er keine nennt. Ohne oder mit `false` kommen alle Stationen, jede mit ihrer Belegung. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `id` | no | string | Statt eines Punkts eine Station, unter der Kennung einer früheren Antwort (`"bnetza-ladesaeulen:1150864"`). |
| `latitude` | no | number | Breite des Punkts (WGS 84), aus einer Ortsauflösung; mit `longitude` Pflicht, wo `id` fehlt. |
| `limit` | no | integer | Höchstzahl Stationen, mindestens 1; Vorgabe 10, Werte über 50 werden als 50 bedient. |
| `longitude` | no | number | Länge des Punkts (WGS 84). |
| `min_power_kw` | no | number | Mindestleistung eines Steckers in kW: nur Stationen mit einem solchen Stecker. |
| `plugs` | no | string | Stecker, mehrere mit Komma in EINEM String, einer genügt: `"type2Socket"`, `"type2Cable"`, `"ccs"`, `"chademo"`, `"mcs"`, `"teslaType2"`, `"type1Socket"`, `"schuko"`, `"cee3"`, `"cee5"`; eine Liste derselben Wörter wird als dieser String gelesen. |
| `radius_m` | no | number | Umkreis in Metern, mehr als 0; Vorgabe 1000, höchstens 10 000. |

## Erreichbare Haltestellen finden — `find_reachable_stops`

*read-only · not destructive · answers from live outside data*

Wie weit komme ich von hier? Die Haltestellen, die man von einem Punkt in Deutschland, nicht in Österreich und der Schweiz, in einer Zeit erreicht — „wie weit komme ich in 30 Minuten?", „welche Orte erreiche ich mit der Bahn in einer Stunde?". Ein Name geht vorher in die Ortsauflösung; eine Verbindung zu einem bestimmten Ziel ist eine andere Frage. **Pflicht**: `latitude`, `longitude`. **Optional**: `minutes` (Vorgabe 30; bis 90, mit `walk`, `bike`, `car` bis 60), `mode` (`transit` Bus und Bahn, Vorgabe; `walk`, `bike`, `car`), `time` (aus `link_datetime`, ohne: jetzt), `limit` (Vorgabe 10), `format`. **Die Antwort**: `stopsTotal` (so viele sind erreichbar), `reachedStops` (die am schnellsten erreichten, mit `minutes` und `arrival`) und, wo das nicht alle sind, `farthest`: je Himmelsrichtung die fernste, mit Ort und Luftlinie (`distanceKm`). **Anleitung**: `get_usage_guide` mit `tool='find_reachable_stops'`. **Anti-Fab**: nur zurückgegebene Haltestellen, Orte und Zeiten nennen; was fehlt, ist deshalb nicht unerreichbar.

| Argument | Required | Type | Description |
|---|---|---|---|
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `latitude` | yes | number | Breite des Startpunkts (WGS 84), aus einer Ortsauflösung. |
| `limit` | no | integer | Wie viele der am schnellsten erreichten Haltestellen einzeln kommen, mindestens 1; Vorgabe 10, Werte über 50 werden als 50 bedient. |
| `longitude` | yes | number | Länge des Startpunkts (WGS 84). |
| `minutes` | no | integer | Wie viele Minuten: 1 bis 90 mit `transit`, 1 bis 60 mit `walk`, `bike` und `car`; Vorgabe 30. |
| `mode` | no | string | `transit` (Bus und Bahn samt Fußwegen, Vorgabe), `walk`, `bike` (das eigene Rad) oder `car` (das eigene Auto). |
| `time` | no | string | Aufbruch, ISO 8601 aus `link_datetime` (ohne Versatz: Berlin). Weglassen: jetzt. |

## Rundwege finden — `find_round_trips`

*read-only · not destructive · answers from live outside data*

Rundwege mit Wunschlänge: bis zu drei Wege von einem Punkt in Deutschland, Österreich oder der Schweiz zurück zu ihm, zu Fuß oder mit dem Rad — „ein Rundweg mit 8 km", „eine Radrunde von zwei Stunden". Ein Name geht vorher in die Ortsauflösung. **Pflicht**: `latitude`, `longitude` und EINES von `length_km` (1–40 zu Fuß, 1–120 mit dem Rad) und `minutes`. **Optional**: `mode` (`walk`, Vorgabe; `bike`), `heading` (Richtung in Grad, 0 Norden), `prefer_flat`, `quiet`, `seed` (andere Vorschläge), `time` (aus `link_datetime`), `render_payload`, `format`. **Die Antwort**: je Rundweg `lengthInMeters`, `durationInSeconds`, `departure`, `arrival`, `direction` (wohin es losgeht), `deviationPercent` (wie weit neben dem Wunsch), `doubledInMeters` (doppelt gegangen). **Anleitung**: `get_usage_guide` mit `tool='find_round_trips'`. **Anti-Fab**: Länge und Dauer wie zurückgegeben nennen, nicht den Wunsch; Orte, Aussicht und Höhenmeter am Weg sagt die Antwort nicht.

| Argument | Required | Type | Description |
|---|---|---|---|
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `heading` | no | number | In welche Richtung es losgehen soll, in Grad: 0 Norden, 90 Osten, 180 Süden, 270 Westen (0 bis 360). |
| `latitude` | yes | number | Breite des Startpunkts (WGS 84), aus einer Ortsauflösung. |
| `length_km` | no | number | Wunschlänge in Kilometern: 1 bis 40 zu Fuß, 1 bis 120 mit dem Rad. Pflicht ist sie oder `minutes`, nie beide. |
| `longitude` | yes | number | Länge des Startpunkts (WGS 84). |
| `minutes` | no | integer | Statt der Länge die Dauer in Minuten: 15 bis 480 zu Fuß, 15 bis 360 mit dem Rad. |
| `mode` | no | string | `walk` (zu Fuß, Vorgabe) oder `bike` (mit dem Rad). |
| `prefer_flat` | no | boolean | `true`: meidet Steigungen. |
| `quiet` | no | boolean | `true`: meidet Hauptstraßen ohne Gehweg bzw. Radweg, so weit es geht. |
| `render_payload` | no | boolean | `true` hängt jeden Rundweg mit seinem Weg auf der Karte an, an den Nutzer adressiert statt an das Modell. |
| `seed` | no | integer | Für andere Vorschläge an derselben Stelle: eine andere ganze Zahl ab 0. |
| `time` | no | string | Aufbruch, ISO 8601 aus `link_datetime` (ohne Versatz: Berlin). Weglassen: jetzt. |

## Tagesroute planen — `day_tour`

*read-only · not destructive · answers from live outside data*

Tagesroute: mehrere Orte mit Aufenthalt zu EINER Tour verbunden — „erst ins Museum, zwei Stunden, dann an den See" —, auf Wunsch geordnet: „in welcher Reihenfolge am besten?" (`best_order`). Statt vieler `connections`; schlägt keine Orte vor. **Pflicht**: `places` — 2 bis 20 in der Reihenfolge der Tour, je `id`/`type` aus der Ortsauflösung oder `lat`/`lon`, dazu `stay_min` und Zeitfenster. **Optional**: `best_order` ordnet die Orte zwischen erstem und letztem (`walk`, `bike`, `car`); `ways` (je Abschnitt `only` oder `prefer`), `start` oder `end`, `round_trip`, `objective`; `shade` nur auf Wunsch, ohne Vorhersage mit `shade_air_temperature` + `shade_cloud_cover` (Simulation), mit `prefer` nennt ein Fußweg `cool_places` (Trinkwasser), Quellen in `attribution`; `render_payload`, `format`. **Antwort**: je Ort Ankunft und Abfahrt, je Abschnitt eine Verbindung, `notes` (was nicht hält), `bestOrder`. **Anleitung**: `get_usage_guide` mit `tool='day_tour'`. **Anti-Fab**: Orte nur aus der Ortsauflösung, Zeiten nur aus `link_datetime`, Öffnungszeiten nur aus einer Quelle; jede `note` sagen.

| Argument | Required | Type | Description |
|---|---|---|---|
| `best_order` | no | string | Nur auf Wunsch („in welcher Reihenfolge am besten?“): ordnet die Orte zwischen dem ersten und dem letzten (mit `round_trip` alle nach dem ersten; 1 bis 18) so, dass die Tour am frühesten endet, zu Fuß `walk`, mit dem Rad `bike` oder mit dem Auto `car`. Nicht neben `ways`, `end`, `objective`, `shade`. |
| `end` | no | string | Statt `start`: spätestens am letzten Ort (mit `round_trip` zurück am ersten), ISO 8601 aus `link_datetime` (ohne Versatz: Berlin); die Tour wird von hinten geplant. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `objective` | no | string | Was gewählt wird, wo ein Aufenthalt eine Spanne lässt: `shortest_tour` (Default), `longest_stays` oder `least_travel`. |
| `places` | yes | array | Die Orte der Tour in ihrer Reihenfolge, 2 bis 20, jeder vorher über die Ortsauflösung bestimmt. |
| `render_payload` | no | boolean | `true` hängt die ganze Antwort der Auskunft an, an den Nutzer adressiert statt an das Modell: jede Verbindung mit ihren Koordinaten und ihrem Weg auf der Karte. |
| `round_trip` | no | boolean | `true`: zurück vom letzten zum ersten Ort. |
| `shade` | no | string | Wie `shade` von `connections`, für jeden Abschnitt: `prefer`, `avoid` oder `off` (Vorgabe). |
| `shade_air_temperature` | no | number | Wie bei `connections`: Lufttemperatur in °C der Simulation für `shade`, −30 bis 50; nur mit `shade_cloud_cover` oder `shade_cloud_cover_percent`. |
| `shade_cloud_cover` | no | integer | Wie bei `connections`: Bewölkung der Simulation in Achteln, 0 bis 8, zu `shade_air_temperature`. |
| `shade_cloud_cover_percent` | no | number | Statt `shade_cloud_cover`: die Bewölkung der Simulation in Prozent, 0 bis 100. |
| `start` | no | string | Frühester Aufbruch am ersten Ort, ISO 8601 aus `link_datetime` (ohne Versatz: Berlin). Ohne `start` und `end`: jetzt. |
| `ways` | no | array | Je Abschnitt (Ort i → Ort i+1; mit `round_trip` der letzte zurück zum ersten), wie gefahren wird. Weniger Einträge als Abschnitte lassen den Rest frei; `{}` sagt nichts. |

## Zeitangabe auflösen — `link_datetime`

*read-only · not destructive · answers from live outside data*

Löst eine Zeit-Nennung in einen absoluten ISO-8601-Zeitpunkt auf — „morgen früh", „heute Abend um 18 Uhr", „in zwei Stunden", „um 8:30". Auch „jetzt"/„now"/„aktuell" wird aufgelöst: nutze das als kanonische Quelle für die aktuelle Zeit, statt dir selbst ein Datum auszudenken. Das Ergebnis (`candidates[].datetime_range.start`) geht direkt als `connections.time` bzw. `departures.time` weiter. Nennt der Nutzer bereits eine vollständige ISO-8601-Zeit mit Offset, ist kein Aufruf nötig. **Pflicht**: `text` — die Nennung, so wie der Nutzer sie schrieb. **Optional**: `lang` (`'de'` Default oder `'en'`) und `tz` (IANA-Name; ohne ihn `Europe/Berlin`); andere Werte sind ein Argument-Fehler. **Was zurückkommt**: EIN Zeitpunkt, kein Fenster — `start` und `end` sind derselbe Instant, in Ortszeit der Zone mit Versatz (`…T21:00:00+01:00`). Eine nicht auflösbare Phrase liefert `candidates: []`; dann nachfragen, statt selbst zu rechnen. **Anleitung**: `get_usage_guide` mit `tool='link_datetime'` — insbesondere, auf welche Stunde eine vage Tageszeit fällt und was dann zu tun ist. **Anti-Fab**: Datum und Uhrzeit sind Fakten wie eine Liniennummer und stammen aus diesem Werkzeug — kein selbst-erfundenes Datum, keine eigene Datums-Arithmetik. Returns `candidates[].datetime_range:{start,end}`.

| Argument | Required | Type | Description |
|---|---|---|---|
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `lang` | no | string | Optional ISO language code (default `de`): `de` or `en`, also with a region (`en-GB`). Another language is an argument error. |
| `text` | yes | string | Free-text time mention to resolve via the rustling NLU. E.g. "morgen früh", "heute Abend um 18 Uhr", "in zwei Stunden". |
| `tz` | no | string | Optional IANA timezone the stated local time is interpreted in (default `Europe/Berlin`). DST-aware. Pass e.g. `"Europe/Berlin"`; omit for the default. The answer is written in this zone's local time with its offset ("8:30" in summer → `08:30:00+02:00`). A name the tz database does not know is an argument error. |

## Anleitung lesen — `get_usage_guide`

*read-only · not destructive · answers from live outside data*

Die ausführliche Anleitung zu den Werkzeugen dieses Katalogs: wofür ein Werkzeug da ist, wogegen es abzugrenzen ist, was seine Argumente bewirken, was zurückkommt und was daraus zitiert werden darf. Die `description` eines Werkzeugs ist die Kurzform, dieser Text die vollständige. **Optional** `tool` — der Name genau eines Werkzeugs, dessen Abschnitt du lesen willst; weggelassen kommt die ganze Anleitung. Lies den Abschnitt eines Werkzeugs, bevor du dessen Filter setzt oder ein leeres Ergebnis als Antwort weitergibst. **Der Abruf ohne `tool` ist teuer**: er bringt die Abschnitte ALLER Werkzeuge dieses Katalogs auf einmal, ein Vielfaches eines einzelnen. Setze `tool`, sobald feststeht, um welches Werkzeug es geht; ohne Argument nur für den Überblick über den ganzen Katalog.

| Argument | Required | Type | Description |
|---|---|---|---|
| `tool` | no | string | Der Name genau eines Werkzeugs aus diesem Katalog, dessen Abschnitt zurückkommen soll. Weglassen für die ganze Anleitung. |

## Verbindung anzeigen — `show_connections`

*read-only · not destructive · answers from live outside data*

**Der Vordereingang für jede Verbindungsfrage eines Menschen**, auch wenn er nur nach Zeiten fragt: plant die Fahrt wie `connections` und liefert sie zusätzlich als Ansicht aus, die ein Wirt mit Ansichten dem Nutzer zeigt — je Verbindung eine Karte mit Zeiten, Dauer, Umstiegen und Echtzeit-Lage. **Beantwortest du einem Menschen eine Verbindungsfrage, ruf dies statt `connections`**, das für Ergebnisse ist, die du weiterverarbeitest. **Pflicht sind BEIDE Endpunkte**, wie dort: ein aufgelöster Ort mit Id und Typ (`origin_id`/`destination_id`, `origin_type`/`destination_type`), die vier Koordinaten-Felder nur für einen Punkt ohne Id: über die Id erreicht der Dienst eine Fläche (See, Park, Bahnhof) am Zugang, die Koordinate eines Treffers ist seine Mitte; `render_payload` entfällt. Die Verlässlichkeit der Umstiege nur auf Wunsch, wie dort: `change_reliability: true` oder `max_miss_risk`. Carsharing nur auf Wunsch, wie dort: `car:sharing` in `access_modes`/`egress_modes`, ein Stationsauto dazu mit `stay_minutes`. Der schattige Weg nur auf Wunsch, wie dort: `shade`, für einen Tag ohne Vorhersage oder ein genanntes Wetter dazu `shade_air_temperature` + `shade_cloud_cover` (Simulation). Der Antwort-Text ist der von `connections` — Abfahrt und Ankunft aus `departs`/`arrives`, nach einem Fußweg die erste Fahrt aus `firstRide`; die Rohdaten daneben tragen nur die Felder, die die Ansicht zeichnet, in Ortszeit wie der Text, ihr Kartenverlauf davon im `_meta`. **Anleitung**: `get_usage_guide` mit `tool='connections'`. **Anti-Fab**: Linien, Zeiten, Halte und Gleise ausschließlich aus dem Output dieses Aufrufs.

| Argument | Required | Type | Description |
|---|---|---|---|
| `access_modes` | no | array | Weg zur ersten Haltestelle: Einträge `fahrzeug[:own\|sharing][:only\|prefer]`, Fahrzeug `walk`, `bike`, `scooter`, `car`, `taxi`; `own`/`sharing` eigenes/geliehenes (sonst gleich wessen); `only` nur damit, `prefer` (Default) neben dem Fußweg. |
| `accessibility_profile` | no | string | Mobility profile by name: `"Standard"` (default), `"WheelchairRobust"`, `"WalkerComfort"`, `"PramComfort"`, `"VisuallyImpaired"` or `"IndividualComfort"`. Each bundles its accessibility constraints and walk speed; another name is an argument error. Where the step-free three (wheelchair, walker, pram) find no stated step-free ride, `accessibility_routing` says what the journeys beside it are; these three and `VisuallyImpaired` note on a walk what the map knows (`additionalInfos.walkNotes`). What each profile constrains is in the usage guide. |
| `accessibility_unknown` | no | string | Nur mit `WheelchairRobust`/`WalkerComfort`/`PramComfort`: `refuse` nimmt nur als stufenfrei Ausgewiesenes, `admit` auch, worüber nichts bekannt ist. Weggelassen: siehe Anleitung. |
| `bike_carriage` | no | boolean \| string | Das Rad fährt auf jeder Fahrt mit: `true` nur auf Fahrten, die es bekanntlich mitnehmen, `'allow_unknown'` auch ohne Angabe. |
| `cancelled` | no | string | `exclude` (Default), `include` (dazu `broken_journeys` mit Grund) oder `mark` (dazu jeder Halt beurteilt und wo neu zu suchen ist). |
| `change_reliability` | no | boolean | `true` nur, wenn der Nutzer nach der Verlässlichkeit der Umstiege fragt: dann sagen `change` und `reliability`, wie oft die Umstiege klappten. Weggelassen: nichts davon, außer mit `max_miss_risk`. |
| `cycling_profile` | no | string | Wer auf dem Rad sitzt, und damit das Tempo der Rad-Abschnitte: `family` (mit kleinen Kindern), `normal` (Default, unverändert) oder `ebike` (Pedelec). Ein anderer Name ist ein Argument-Fehler. |
| `cycling_speed` | no | number | Rad-Tempo in Metern/Sekunde, 1 bis 12 — außerhalb ein Argument-Fehler. Überschreibt `cycling_profile`. Richtwerte: Familie ≈2.8, normal ≈5, Pedelec ≈6.5. |
| `destination_id` | no | string | Destination id. Same form as `origin_id`. |
| `destination_lat` | no | number | Breite des Ziels, mit `destination_lon`: nur für einen Punkt ohne Id. Ein aufgelöster Ort geht mit Id und Typ (`destination_id`, `destination_type`); sonst wie `origin_lat`. |
| `destination_lon` | no | number | Destination longitude. Goes with `destination_lat`. |
| `destination_type` | no | string | What `destination_id` is. Same values as `origin_type`. |
| `egress_modes` | no | array | Wie `access_modes`, für den Weg von der letzten Haltestelle. |
| `exclude_lines` | no | array | Line blacklist, same token form as `only_lines`. A journey is dropped if any transit leg uses one of them. |
| `extended` | no | boolean | `true` keeps the map data in the text: every stop's coordinate, every leg's polyline, and the whole stop sequence with them — for an application that DRAWS the route, at two to three times the answer. A chat client leaves it off. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `include_rental_bike` | no | boolean | `true` adds a rental-bike leg (park-and-bike / station rental). Equivalent to naming `"bike"` in `modes` together with a transit mode. |
| `is_arrival_time` | no | boolean | `true` reads `time` as the desired ARRIVAL time instead of the departure time. |
| `lang` | no | string | Die Sprache der Namen: `'de'` (Vorgabe), `'it'`, `'fr'`, auch mit Region (`'de-CH'`). |
| `limit` | no | integer | Maximum number of journeys, at least 1. Default 5, values above 15 are served as 15. |
| `max_miss_risk` | no | number | Ab welchem Risiko, einen Umstieg zu verpassen, eine verlässlichere Alternative daneben steht: ein Anteil von 0 bis 1 (`0.1` = 10 %), auch ohne `change_reliability`. Weggelassen: keine Alternative. |
| `max_transfers` | no | integer | Upper bound on interchanges: `0` = direct, up to `3`; another number is an argument error. Omit unless the user constrains transfers: the backend then derives the search depth from the trip's air-line distance and escalates it when the first attempt finds nothing, so omitting never loses a connection. |
| `max_walk_from_origin` | no | integer | Höchstens so weit zu Fuß vom Start zur ersten Haltestelle, Meter über die Straße: ganze Meter von 1 bis 5000; darüber gilt 5000, und `not_considered` sagt es. |
| `max_walk_meters` | no | integer | Cap on the summed walking DISTANCE in metres. Works like `max_walk_minutes`, on the metres walked. |
| `max_walk_minutes` | no | integer | Cap on the summed walking TIME in minutes, at least 1: every journey of the answer keeps to it. |
| `max_walk_to_destination` | no | integer | Wie `max_walk_from_origin`, von der letzten Haltestelle zum Ziel. |
| `mobility_profile` | no | string | How the first and the last mile may be covered, by name: `"transit"` (default — both ends on foot), `"transit_plus_sharing"` (a shared bike), `"door_to_door"` (being driven), `"park_and_ride"` or `"bike_and_ride"` (one's OWN car or bicycle, left where the transit leg starts). Another name is an argument error. It widens those two ends, restricts no ride and promises nothing. When to set which, and how it composes with `modes`, is in the usage guide. |
| `modes` | no | array | Transport-mode restriction, not a preference: nothing outside the list is planned. The footpath always stays allowed — the way to, from and between stops goes on foot — while `["foot"]` on its own plans no ride at all. Entries: `"bike"`, `"bike_rental"`, `"foot"`, `"car"`, `"taxi"`, `"scooter"`, `"transit"`, `"bus"`, `"tram"`, `"rail"`, `"subway"`, `"ferry"`, `"air"` (flights); several combine. An entry outside that list is an argument error, not a dropped filter. Omitted or empty = all standard transit modes, the ferry included, and a flight where one arrives sooner; `"transit"` = the same without flights. Set only when the user insists on a mode; the guide has the vocabulary and the traps. |
| `no_change_at` | no | array | Halt-Ids wie `origin_id`, an denen keine Verbindung umsteigt. |
| `not_via` | no | array | Halt-Ids wie `origin_id`, die keine Verbindung berührt. |
| `only_lines` | no | array | Line whitelist. Entries are line tokens as printed on the vehicle (`"6"`, `"U3"`); a journey is kept only if every transit leg uses one of them. |
| `origin_id` | no | string | Origin id: the resolver's `main` id as handed out — for a stop a DHID (`de:NNNNN:NNN`, `at:…`, `ch:…`, `it:…`) or a station id (`Parentch:1:sloid:3000`), else the address or POI id. Resolve the place first — a name here is an argument error. |
| `origin_lat` | no | number | Breite des Starts (WGS 84), mit `origin_lon`: nur für einen Punkt ohne Id. Ein aufgelöster Ort geht mit Id und Typ (`origin_id`, `origin_type`), seine Koordinate nur als der eine Versuch, wenn seine Id abgelehnt wird. |
| `origin_lon` | no | number | Origin longitude. Goes with `origin_lat`. |
| `origin_type` | no | string | What `origin_id` is: `"stop"` (default), `"address"` or `"poi"`. The backend resolves an address or a POI to its real name from the id. |
| `park_and_ride_charging` | no | boolean | `true`: das eigene Auto parkt nur an einem P+R-Platz mit Ladesäule in 150 m, an jedem Ende, an dem es fährt (`mobility_profile` `park_and_ride`, `car:own` in `access_modes`/`egress_modes`); die Fahrt dorthin nennt die Säulen und die Leistung je Stecker in `charging`. Ohne eigenes Auto: `not_considered`. |
| `park_and_ride_charging_min_power_kw` | no | number | Mindestleistung eines Steckers der Ladesäule am P+R-Platz in kW, ab 0; verlangt die Säule auch ohne `park_and_ride_charging`. |
| `prefer_flat` | no | boolean | `true` plant die hügel-ärmste statt der sonst gewählten Rad-Route: die Suche gewichtet die Steigung und nimmt dafür Umwege in Kauf, nur auf Rad-Abschnitten. Keine Zusage — ohne flachere Alternative kommt dieselbe Route; die Höhenmeter der Antwort sagen es. Wann setzen: die Anleitung. |
| `shade` | no | string | Schattigerer Weg: `prefer` wiegt auf Fußwegen an den Enden und Wegen allein einen Meter in der Sonne schwerer, an warmen Tagen mit direkter Sonne; `avoid` den sonnigen Weg an kalten Tagen, einen Meter im Schatten schwerer, bei direkter Sonne; `off` (Vorgabe) keins. Der Weg nennt es in `shade`. |
| `shade_air_temperature` | no | number | Wetter einer Simulation für `shade` statt der Vorhersage: Lufttemperatur in °C, −30 bis 50; nur mit `shade_cloud_cover` oder `shade_cloud_cover_percent`. |
| `shade_cloud_cover` | no | integer | Bewölkung der Simulation in Achteln, 0 (wolkenlos) bis 8 (bedeckt), zu `shade_air_temperature`. |
| `shade_cloud_cover_percent` | no | number | Statt `shade_cloud_cover`: die Bewölkung der Simulation in Prozent, 0 bis 100. |
| `stay_minutes` | no | integer | Aufenthalt am Ziel, 0–1440 Minuten: ein Leihfahrzeug mit fester Station fährt damit hin und zurück; ohne ihn keins. |
| `submodes_allow` | no | array | Fine submode whitelist — finer than `modes`, which only separates bus/tram/rail/subway. Entries: `"sbahn"`, `"regionalbahn"`, `"ice"`, `"ic"`, `"ir"`, `"nj"`, `"fernverkehr"`, `"stadtbahn"`, `"ubahn"`, `"bus"`, `"regionalbus"`, `"stadtbus"`, `"flug"` (flights). A journey is kept only if every transit leg matches one. |
| `submodes_deny` | no | array | Fine submode blacklist, same vocabulary as `submodes_allow`. A journey is dropped if any transit leg matches one. |
| `taxi_pickup` | no | string | Wo das Taxi die Fahrten trifft: `door` (Default, am Halt) oder `rank` (am Taxistand). |
| `time` | no | string | ISO 8601; without an offset local time in Berlin (`"2026-11-06T08:30"`). Omit to plan from now. Resolve a spoken time with the time tool rather than computing one. |
| `turn_by_turn` | no | string | Abbiegehinweise der Wege über die Straße EINER Verbindung: ihre `id` aus einer Antwort (Weg allein `walk`, `bike`, `car`). Nur wenn der Nutzer nach dem Weg selbst fragt; sonst keine. |
| `verbosity` | no | string | How much of each journey comes back: `"compact"` (default — everything an answer is cited from) or `"full"` (adds the stops in between). A third word is an argument error, not the default. |
| `via_id` | no | string | Intermediate stop the route must pass through („über X"), as an id in the same form as `origin_id`. The route is then planned A → via → B. |
| `via_lat` | no | number | Breite des Zwischenhalts, mit `via_lon`: nur für einen Punkt ohne Id. Ein aufgelöster Ort geht mit Id und Typ (`via_id`, `via_type`). |
| `via_lon` | no | number | Via longitude. Goes with `via_lat`. |
| `via_type` | no | string | What `via_id` is. Same values as `origin_type`. |
| `vias` | no | array | Zwischenhalte in Reiserichtung, höchstens 4, statt `via_id`/`via_lat`/`via_lon`: je `id`+`type` wie ein Endpunkt (`lat`+`lon` nur ohne Id), dazu `kind`, `stay_minutes`. |
| `walk_speed` | no | number | Walking speed of the foot legs in metres/second, between 0.3 and 3 m/s — outside that it is an argument error. Default ≈1.33, slow ≈0.7, brisk ≈2.0. Overrides the walk speed of `accessibility_profile`. |

## Abfahrtstafel anzeigen — `show_departures`

*read-only · not destructive · answers from live outside data*

**Der Vordereingang für jede Abfahrtsfrage eines Menschen**: liest die Tafel einer Haltestelle wie `departures` und liefert sie zusätzlich als Ansicht aus, die ein Wirt mit Ansichten dem Nutzer zeigt — je Abfahrt Linie, Ziel, Gleis/Steig, Zeit und Echtzeit-Lage. **Beantwortest du einem Menschen eine Abfahrtsfrage, ruf dies statt `departures`**, das für Ergebnisse ist, die du weiterverarbeitest. **Pflicht ist die Halte-Id**, wie dort: `id` — eine Id aus `resolve_location`, kein Haltestellen-Name; `render_payload` entfällt. Der Antwort-Text ist der von `departures`; die Rohdaten daneben tragen nur die Felder, die die Ansicht zeichnet. **Anleitung**: `get_usage_guide` mit `tool='departures'`. **Anti-Fab**: Linien, Ziele, Zeiten und Gleise ausschließlich aus dem Output dieses Aufrufs.

| Argument | Required | Type | Description |
|---|---|---|---|
| `arrival_departure` | no | string | `"arrivals"` (when vehicles reach `id`) or `"departures"` (default) — a third value is an argument error. Wins over `is_arrival_time` when both are set. |
| `bearing_tolerance` | no | number | Angular tolerance in degrees for `target_bearing`, 0 to 180, only beside it. Default ±60°. |
| `direction` | no | string | Name of a stop the user wants to head TOWARD („Richtung Wettbergen") — not a routing destination. The board keeps only departures heading that way, whether the named stop is the terminus or a stop downstream of the queried one. Matching is case-insensitive and area-prefix-tolerant. |
| `extended` | no | boolean | `true` keeps the map data in the text: every stop's coordinate, the whole course of each run, and each departure's way (`pathOnMap`, `pathSource`, `additionalInfos.pathKind`) — for an application that DRAWS the board. It multiplies the answer. A chat client leaves it off. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `id` | yes | string | Stop id to read the board of, as the resolver hands it out: a DHID (`"de:03241:57"`, `at:…`, `ch:…`, `it:…`) or a station id (`"Parentch:1:sloid:3000"`). Resolve the stop first — a name here is an argument error. |
| `is_arrival_time` | no | boolean | `true` reads `time` as an ARRIVAL time — the same as `arrival_departure = "arrivals"`. |
| `lang` | no | string | Die Sprache der Namen: `'de'` (Vorgabe), `'it'`, `'fr'`, auch mit Region (`'de-CH'`). |
| `last_of_window` | no | boolean | Which end of a `time_range_seconds` window to read: omitted or `false` the FIRST departures, `true` the LAST ones (the end-of-service question). An answer carrying `window_truncated: true` beside its board did NOT reach the window's end — its last entry is then not the last departure. Without a window it has no effect. |
| `limit` | no | integer | Maximum number of departures, at least 1. Default 5, values above 15 are served as 15. |
| `lines` | no | array | Only the departures of these lines, by the ids a board writes: the line alone (either direction) as at `mot.line.id`, or line@direction as at `mot.line.direction.ids` (`"de:VBN-VH:6002:_3@0"`); several combine. A line NUMBER (`"9"`) is no id — read the id off a board first. An entry that is no line is an argument error. |
| `modes` | no | array | Transport-mode filter; the board then shows nothing else. Entries: `"bus"`, `"tram"`, `"subway"`, `"train"`/`"rail"`, `"ferry"`, `"air"` (flights), `"transit"` (all of them but flights); several combine. Another entry — a street mode, a misspelling — is an argument error, not a dropped filter: a board lists scheduled services. Omitted or empty = all modes. A Stadtbahn or light-rail mention needs BOTH labels — `["tram","subway"]`: which of the two such a network carries depends on the dataset rather than on the vehicle. Set the filter only when the user really asks for a vehicle type; the guide has the rest of the vocabulary and the traps. |
| `target_bearing` | no | number | Target bearing in degrees, 0 to 360 (0=N, 90=E, 180=S, 270=W), for a SOFT direction („Richtung Norden", „Richtung Stadt") instead of a stop name. The board keeps only departures whose course lies within `bearing_tolerance` of it. Mutually exclusive with `direction`. |
| `time` | no | string | ISO 8601; without an offset local time in Berlin (`"2026-11-06T08:30"`). Omit for now. Resolve a spoken time with the time tool rather than computing one. |
| `time_range_seconds` | no | integer | Time WINDOW in seconds, at least 1, starting at `time`. Together with `last_of_window` it reads the last rides before the window ends: pick it so the window ENDS where the question does. The last ride of a day is `first_last`. Omit for a normal next-N lookup. |
| `verbosity` | no | string | How much of each departure comes back: `"compact"` (default — everything an answer is cited from) or `"full"` (adds the onward stops of the run, and with them the per-stop cancellation marker). A third word is an argument error, not the default. |

## Verbindung schlank anzeigen — `show_connections_slim`

*read-only · not destructive · answers from live outside data*

**Dieselbe Verbindungs-Ansicht wie `show_connections`, nur schlank ausgeliefert**: das Kartenwerk lädt die Ansicht als Skript, statt es mitzubringen. **Nimm dies nur, wenn ausdrücklich nach der schlanken Auslieferung gefragt wird** — sonst `show_connections`. Sonst unverändert: plant die Fahrt wie `connections` und liefert sie zusätzlich als Ansicht aus. **Pflicht sind BEIDE Endpunkte**, wie dort: ein aufgelöster Ort mit Id und Typ (`origin_id`/`destination_id`, `origin_type`/`destination_type`), die vier Koordinaten-Felder nur für einen Punkt ohne Id: über die Id erreicht der Dienst eine Fläche (See, Park, Bahnhof) am Zugang, die Koordinate eines Treffers ist seine Mitte; `render_payload` entfällt. Die Verlässlichkeit der Umstiege nur auf Wunsch, wie dort: `change_reliability: true` oder `max_miss_risk`. Carsharing nur auf Wunsch, wie dort: `car:sharing` in `access_modes`/`egress_modes`, ein Stationsauto dazu mit `stay_minutes`. Der schattige Weg nur auf Wunsch, wie dort: `shade`, für einen Tag ohne Vorhersage oder ein genanntes Wetter dazu `shade_air_temperature` + `shade_cloud_cover` (Simulation). Der Antwort-Text ist der von `connections` — Abfahrt und Ankunft aus `departs`/`arrives`, nach einem Fußweg die erste Fahrt aus `firstRide`; die Rohdaten daneben tragen nur die Felder, die die Ansicht zeichnet, in Ortszeit wie der Text, ihr Kartenverlauf davon im `_meta`. **Anleitung**: `get_usage_guide` mit `tool='connections'`. **Anti-Fab**: Linien, Zeiten, Halte und Gleise ausschließlich aus dem Output dieses Aufrufs.

| Argument | Required | Type | Description |
|---|---|---|---|
| `access_modes` | no | array | Weg zur ersten Haltestelle: Einträge `fahrzeug[:own\|sharing][:only\|prefer]`, Fahrzeug `walk`, `bike`, `scooter`, `car`, `taxi`; `own`/`sharing` eigenes/geliehenes (sonst gleich wessen); `only` nur damit, `prefer` (Default) neben dem Fußweg. |
| `accessibility_profile` | no | string | Mobility profile by name: `"Standard"` (default), `"WheelchairRobust"`, `"WalkerComfort"`, `"PramComfort"`, `"VisuallyImpaired"` or `"IndividualComfort"`. Each bundles its accessibility constraints and walk speed; another name is an argument error. Where the step-free three (wheelchair, walker, pram) find no stated step-free ride, `accessibility_routing` says what the journeys beside it are; these three and `VisuallyImpaired` note on a walk what the map knows (`additionalInfos.walkNotes`). What each profile constrains is in the usage guide. |
| `accessibility_unknown` | no | string | Nur mit `WheelchairRobust`/`WalkerComfort`/`PramComfort`: `refuse` nimmt nur als stufenfrei Ausgewiesenes, `admit` auch, worüber nichts bekannt ist. Weggelassen: siehe Anleitung. |
| `bike_carriage` | no | boolean \| string | Das Rad fährt auf jeder Fahrt mit: `true` nur auf Fahrten, die es bekanntlich mitnehmen, `'allow_unknown'` auch ohne Angabe. |
| `cancelled` | no | string | `exclude` (Default), `include` (dazu `broken_journeys` mit Grund) oder `mark` (dazu jeder Halt beurteilt und wo neu zu suchen ist). |
| `change_reliability` | no | boolean | `true` nur, wenn der Nutzer nach der Verlässlichkeit der Umstiege fragt: dann sagen `change` und `reliability`, wie oft die Umstiege klappten. Weggelassen: nichts davon, außer mit `max_miss_risk`. |
| `cycling_profile` | no | string | Wer auf dem Rad sitzt, und damit das Tempo der Rad-Abschnitte: `family` (mit kleinen Kindern), `normal` (Default, unverändert) oder `ebike` (Pedelec). Ein anderer Name ist ein Argument-Fehler. |
| `cycling_speed` | no | number | Rad-Tempo in Metern/Sekunde, 1 bis 12 — außerhalb ein Argument-Fehler. Überschreibt `cycling_profile`. Richtwerte: Familie ≈2.8, normal ≈5, Pedelec ≈6.5. |
| `destination_id` | no | string | Destination id. Same form as `origin_id`. |
| `destination_lat` | no | number | Breite des Ziels, mit `destination_lon`: nur für einen Punkt ohne Id. Ein aufgelöster Ort geht mit Id und Typ (`destination_id`, `destination_type`); sonst wie `origin_lat`. |
| `destination_lon` | no | number | Destination longitude. Goes with `destination_lat`. |
| `destination_type` | no | string | What `destination_id` is. Same values as `origin_type`. |
| `egress_modes` | no | array | Wie `access_modes`, für den Weg von der letzten Haltestelle. |
| `exclude_lines` | no | array | Line blacklist, same token form as `only_lines`. A journey is dropped if any transit leg uses one of them. |
| `extended` | no | boolean | `true` keeps the map data in the text: every stop's coordinate, every leg's polyline, and the whole stop sequence with them — for an application that DRAWS the route, at two to three times the answer. A chat client leaves it off. |
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `include_rental_bike` | no | boolean | `true` adds a rental-bike leg (park-and-bike / station rental). Equivalent to naming `"bike"` in `modes` together with a transit mode. |
| `is_arrival_time` | no | boolean | `true` reads `time` as the desired ARRIVAL time instead of the departure time. |
| `lang` | no | string | Die Sprache der Namen: `'de'` (Vorgabe), `'it'`, `'fr'`, auch mit Region (`'de-CH'`). |
| `limit` | no | integer | Maximum number of journeys, at least 1. Default 5, values above 15 are served as 15. |
| `max_miss_risk` | no | number | Ab welchem Risiko, einen Umstieg zu verpassen, eine verlässlichere Alternative daneben steht: ein Anteil von 0 bis 1 (`0.1` = 10 %), auch ohne `change_reliability`. Weggelassen: keine Alternative. |
| `max_transfers` | no | integer | Upper bound on interchanges: `0` = direct, up to `3`; another number is an argument error. Omit unless the user constrains transfers: the backend then derives the search depth from the trip's air-line distance and escalates it when the first attempt finds nothing, so omitting never loses a connection. |
| `max_walk_from_origin` | no | integer | Höchstens so weit zu Fuß vom Start zur ersten Haltestelle, Meter über die Straße: ganze Meter von 1 bis 5000; darüber gilt 5000, und `not_considered` sagt es. |
| `max_walk_meters` | no | integer | Cap on the summed walking DISTANCE in metres. Works like `max_walk_minutes`, on the metres walked. |
| `max_walk_minutes` | no | integer | Cap on the summed walking TIME in minutes, at least 1: every journey of the answer keeps to it. |
| `max_walk_to_destination` | no | integer | Wie `max_walk_from_origin`, von der letzten Haltestelle zum Ziel. |
| `mobility_profile` | no | string | How the first and the last mile may be covered, by name: `"transit"` (default — both ends on foot), `"transit_plus_sharing"` (a shared bike), `"door_to_door"` (being driven), `"park_and_ride"` or `"bike_and_ride"` (one's OWN car or bicycle, left where the transit leg starts). Another name is an argument error. It widens those two ends, restricts no ride and promises nothing. When to set which, and how it composes with `modes`, is in the usage guide. |
| `modes` | no | array | Transport-mode restriction, not a preference: nothing outside the list is planned. The footpath always stays allowed — the way to, from and between stops goes on foot — while `["foot"]` on its own plans no ride at all. Entries: `"bike"`, `"bike_rental"`, `"foot"`, `"car"`, `"taxi"`, `"scooter"`, `"transit"`, `"bus"`, `"tram"`, `"rail"`, `"subway"`, `"ferry"`, `"air"` (flights); several combine. An entry outside that list is an argument error, not a dropped filter. Omitted or empty = all standard transit modes, the ferry included, and a flight where one arrives sooner; `"transit"` = the same without flights. Set only when the user insists on a mode; the guide has the vocabulary and the traps. |
| `no_change_at` | no | array | Halt-Ids wie `origin_id`, an denen keine Verbindung umsteigt. |
| `not_via` | no | array | Halt-Ids wie `origin_id`, die keine Verbindung berührt. |
| `only_lines` | no | array | Line whitelist. Entries are line tokens as printed on the vehicle (`"6"`, `"U3"`); a journey is kept only if every transit leg uses one of them. |
| `origin_id` | no | string | Origin id: the resolver's `main` id as handed out — for a stop a DHID (`de:NNNNN:NNN`, `at:…`, `ch:…`, `it:…`) or a station id (`Parentch:1:sloid:3000`), else the address or POI id. Resolve the place first — a name here is an argument error. |
| `origin_lat` | no | number | Breite des Starts (WGS 84), mit `origin_lon`: nur für einen Punkt ohne Id. Ein aufgelöster Ort geht mit Id und Typ (`origin_id`, `origin_type`), seine Koordinate nur als der eine Versuch, wenn seine Id abgelehnt wird. |
| `origin_lon` | no | number | Origin longitude. Goes with `origin_lat`. |
| `origin_type` | no | string | What `origin_id` is: `"stop"` (default), `"address"` or `"poi"`. The backend resolves an address or a POI to its real name from the id. |
| `park_and_ride_charging` | no | boolean | `true`: das eigene Auto parkt nur an einem P+R-Platz mit Ladesäule in 150 m, an jedem Ende, an dem es fährt (`mobility_profile` `park_and_ride`, `car:own` in `access_modes`/`egress_modes`); die Fahrt dorthin nennt die Säulen und die Leistung je Stecker in `charging`. Ohne eigenes Auto: `not_considered`. |
| `park_and_ride_charging_min_power_kw` | no | number | Mindestleistung eines Steckers der Ladesäule am P+R-Platz in kW, ab 0; verlangt die Säule auch ohne `park_and_ride_charging`. |
| `prefer_flat` | no | boolean | `true` plant die hügel-ärmste statt der sonst gewählten Rad-Route: die Suche gewichtet die Steigung und nimmt dafür Umwege in Kauf, nur auf Rad-Abschnitten. Keine Zusage — ohne flachere Alternative kommt dieselbe Route; die Höhenmeter der Antwort sagen es. Wann setzen: die Anleitung. |
| `shade` | no | string | Schattigerer Weg: `prefer` wiegt auf Fußwegen an den Enden und Wegen allein einen Meter in der Sonne schwerer, an warmen Tagen mit direkter Sonne; `avoid` den sonnigen Weg an kalten Tagen, einen Meter im Schatten schwerer, bei direkter Sonne; `off` (Vorgabe) keins. Der Weg nennt es in `shade`. |
| `shade_air_temperature` | no | number | Wetter einer Simulation für `shade` statt der Vorhersage: Lufttemperatur in °C, −30 bis 50; nur mit `shade_cloud_cover` oder `shade_cloud_cover_percent`. |
| `shade_cloud_cover` | no | integer | Bewölkung der Simulation in Achteln, 0 (wolkenlos) bis 8 (bedeckt), zu `shade_air_temperature`. |
| `shade_cloud_cover_percent` | no | number | Statt `shade_cloud_cover`: die Bewölkung der Simulation in Prozent, 0 bis 100. |
| `stay_minutes` | no | integer | Aufenthalt am Ziel, 0–1440 Minuten: ein Leihfahrzeug mit fester Station fährt damit hin und zurück; ohne ihn keins. |
| `submodes_allow` | no | array | Fine submode whitelist — finer than `modes`, which only separates bus/tram/rail/subway. Entries: `"sbahn"`, `"regionalbahn"`, `"ice"`, `"ic"`, `"ir"`, `"nj"`, `"fernverkehr"`, `"stadtbahn"`, `"ubahn"`, `"bus"`, `"regionalbus"`, `"stadtbus"`, `"flug"` (flights). A journey is kept only if every transit leg matches one. |
| `submodes_deny` | no | array | Fine submode blacklist, same vocabulary as `submodes_allow`. A journey is dropped if any transit leg matches one. |
| `taxi_pickup` | no | string | Wo das Taxi die Fahrten trifft: `door` (Default, am Halt) oder `rank` (am Taxistand). |
| `time` | no | string | ISO 8601; without an offset local time in Berlin (`"2026-11-06T08:30"`). Omit to plan from now. Resolve a spoken time with the time tool rather than computing one. |
| `turn_by_turn` | no | string | Abbiegehinweise der Wege über die Straße EINER Verbindung: ihre `id` aus einer Antwort (Weg allein `walk`, `bike`, `car`). Nur wenn der Nutzer nach dem Weg selbst fragt; sonst keine. |
| `verbosity` | no | string | How much of each journey comes back: `"compact"` (default — everything an answer is cited from) or `"full"` (adds the stops in between). A third word is an argument error, not the default. |
| `via_id` | no | string | Intermediate stop the route must pass through („über X"), as an id in the same form as `origin_id`. The route is then planned A → via → B. |
| `via_lat` | no | number | Breite des Zwischenhalts, mit `via_lon`: nur für einen Punkt ohne Id. Ein aufgelöster Ort geht mit Id und Typ (`via_id`, `via_type`). |
| `via_lon` | no | number | Via longitude. Goes with `via_lat`. |
| `via_type` | no | string | What `via_id` is. Same values as `origin_type`. |
| `vias` | no | array | Zwischenhalte in Reiserichtung, höchstens 4, statt `via_id`/`via_lat`/`via_lon`: je `id`+`type` wie ein Endpunkt (`lat`+`lon` nur ohne Id), dazu `kind`, `stay_minutes`. |
| `walk_speed` | no | number | Walking speed of the foot legs in metres/second, between 0.3 and 3 m/s — outside that it is an argument error. Default ≈1.33, slow ≈0.7, brisk ≈2.0. Overrides the walk speed of `accessibility_profile`. |

## Rundwege anzeigen — `show_round_trips`

*read-only · not destructive · answers from live outside data*

**Der Vordereingang für jede Rundweg-Frage eines Menschen**: sucht wie `find_round_trips` und liefert die Rundwege zusätzlich als Ansicht aus, die ein Wirt mit Ansichten dem Nutzer zeigt — je Rundweg eine Karte mit Länge, Dauer und Zeiten, der gewählte auf der Landkarte. **Beantwortest du einem Menschen eine Rundweg-Frage, ruf dies statt `find_round_trips`**, das für Ergebnisse ist, die du weiterverarbeitest. **Pflicht**, wie dort: `latitude`, `longitude` und EINES von `length_km` und `minutes`; `render_payload` entfällt. Der Antwort-Text ist der von `find_round_trips`; die Rohdaten daneben tragen nur die Felder, die die Ansicht zeichnet, die Linien davon im `_meta`. **Anleitung**: `get_usage_guide` mit `tool='find_round_trips'`. **Anti-Fab**: Längen und Zeiten ausschließlich aus dem Output dieses Aufrufs.

| Argument | Required | Type | Description |
|---|---|---|---|
| `format` | no | string | Answer serialisation: `"toon"` (default) or `"json"` — the detail is in `get_usage_guide`. **An agent leaves this out.** |
| `heading` | no | number | In welche Richtung es losgehen soll, in Grad: 0 Norden, 90 Osten, 180 Süden, 270 Westen (0 bis 360). |
| `latitude` | yes | number | Breite des Startpunkts (WGS 84), aus einer Ortsauflösung. |
| `length_km` | no | number | Wunschlänge in Kilometern: 1 bis 40 zu Fuß, 1 bis 120 mit dem Rad. Pflicht ist sie oder `minutes`, nie beide. |
| `longitude` | yes | number | Länge des Startpunkts (WGS 84). |
| `minutes` | no | integer | Statt der Länge die Dauer in Minuten: 15 bis 480 zu Fuß, 15 bis 360 mit dem Rad. |
| `mode` | no | string | `walk` (zu Fuß, Vorgabe) oder `bike` (mit dem Rad). |
| `prefer_flat` | no | boolean | `true`: meidet Steigungen. |
| `quiet` | no | boolean | `true`: meidet Hauptstraßen ohne Gehweg bzw. Radweg, so weit es geht. |
| `seed` | no | integer | Für andere Vorschläge an derselben Stelle: eine andere ganze Zahl ab 0. |
| `time` | no | string | Aufbruch, ISO 8601 aus `link_datetime` (ohne Versatz: Berlin). Weglassen: jetzt. |

<!-- tools:end -->
