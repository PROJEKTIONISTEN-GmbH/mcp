# MobilityMCP — example prompts

Written the way somebody actually asks. Each one is followed by what the server
does with it, so you can tell a good answer from a plausible one.

The questions are German because the data is: stop names, line designations and
disruption texts come out of German timetable data and are answered in the
words they are filed under.

## A journey

> Wie komme ich morgen früh um 8 von Hannover Hauptbahnhof nach Braunschweig?

`link_datetime` turns „morgen früh um 8" into an instant, `resolve_location`
turns both station names into ids, and `connections` plans the ride. The answer
names departure and arrival, the lines, and every change. Ask it in a client
that draws, and `show_connections` answers the same journey with a view beside
it.

## What is leaving right now

> Was fährt in den nächsten 20 Minuten von der Haltestelle Aegidientorplatz?

`resolve_location` for the stop, `link_datetime` for „jetzt", then `departures`.
The board comes back with line, destination, platform and the real-time
departure where the source has one.

## Whether something is wrong on the line

> Gibt es gerade Störungen bei der Linie 4 in Hannover?

`disruptions`, narrowed to the line and the area. Two things worth knowing about
the answer: it covers Lower Saxony, Bremen and Hamburg, and it says so in its
own `coverage` field — outside that area an empty answer means *no data*, not
*no disruptions*.

## A few hours in a town

> Ich habe vier Stunden in Goslar, ab dem Bahnhof — was kann ich mir ansehen? Die Kaiserpfalz will ich auf jeden Fall sehen.

`resolve_location` for the station, `link_datetime` for the start, then
`suggest_tour` with the four hours: up to three tours, each its places in order
with the time at each and the walk between them, and every place with its
source, licence and holder. To keep the Kaiserpfalz in a tour, or to leave a
place out, the agent sends that tour back with `hold` or `exclude` and the
arguments the answer handed it (`ask_again`) — only the section around the place
changes. Asked with `connect`, each section also says whether bus and train keep
its time.

## Where to charge on the way

> Wo kann ich in der Nähe vom Hauptbahnhof Hannover mein E-Auto laden? Ich brauche CCS.

`resolve_location` for the station, then `find_charging_stations` with its
coordinate and `plugs: 'ccs'` (or `min_power_kw: 50` for fast charging). The
stations come nearest first, each with operator, address, charging points, the
highest power of a plug and its plugs. The agent names the credit
„Bundesnetzagentur.de (CC BY 4.0)“ with them. It calls a point free only where
the occupancy says so, with the time of the report; where the occupancy is
unknown, it says that.

> Ist in der Nähe vom TUI-Campus in Hannover gerade eine Ladesäule mit mindestens 150 kW frei?

`find_charging_stations` with the coordinate, `min_power_kw: 150` and
`available: true`. Power and plug of the free point are then the ones its
operator reports. The answer names the state („frei, Stand 02:57 Uhr“), the
power of the free point and its price without a contract, if the operator states
one.

> Ich fahre mit dem E-Auto von Immensen bis zu einem P+R-Platz und dann mit der Bahn zum Kröpcke. Wo kann ich beim Parken laden?

`connections` with `mobility_profile: 'park_and_ride'` and
`park_and_ride_charging: true`: the car is left only at a site with a station
within 150 m. The drive there names the stations, each with its distance, and
the highest power of each plug („Typ 2 bis 22 kW, CCS bis 75 kW“). For a trip
over several days by electric car, `suggest_tour` takes `electric_car` among the
`preferences` and names the station nearest each lodging, and the place of each
day.

## How far you get

> Wie weit komme ich vom Hauptbahnhof Hannover mit Bus und Bahn in 30 Minuten?

`resolve_location` for the station, then `find_reachable_stops` with its
coordinate and `minutes: 30`. The answer says how many stops are in reach, names
the soonest with their arrival and the farthest in each direction with its
distance as the crow flies: „nach Osten bis Anderten-Misburg“. A stop it does not
name is not out of reach for that; `connections` answers for a particular one.

## A round trip of a certain length

> Ich möchte ab dem Celler Schloss einen Rundweg von etwa 3 km gehen.

`resolve_location` for the start, then `find_round_trips` with its coordinate and
`length_km: 3` — or `minutes: 45` where you name a time instead. Up to three
round trips come back, each with its real length and duration, the direction it
leads in and up to two streets only that one takes: „nach Süden über Fundumstraße
und Mühlenstraße“. When you are back it says only where you name a time to set out.
If none of them suits you, `seed: 1` gives others. In a host that draws,
`show_round_trips` puts them on a map.

## Several places in the best order

> Ich will heute zu Fuß zum Schloss, zum Bomann-Museum und in den Französischen
> Garten in Celle, ab Bahnhof und wieder zurück. In welcher Reihenfolge am besten?

`resolve_location` for each place, `link_datetime` for the start, then `day_tour`
with the station first in `places`, `round_trip: true` and `best_order: 'walk'`.
The answer names the order, the walk between each two places and when you are at
each. Name how long you want to stay (`stay_min`) or when a place has to be
reached (`arrive_before`), and the order keeps to it; where none can, the answer
says so. Without `best_order` the places stay in your order, and each way may be
one by bus or train.

## Where a line runs

> Welche Heide-Shuttle-Linien gibt es, und wo fahren sie entlang?

`line_course` is the one tool of the set that is keyed on a **line** rather than
on a place or a time. It answers the stop sequence and the drawn course, so a
client with a map can put it on one.

## An address you only have as a coordinate

> Ich stehe bei 52.3759, 9.7320 — welche Haltestellen sind in der Nähe?

`nearby` for the stops around the point; `reverse_geocode` if you also want to
know what the point itself is called.

## What it will not do

> Wie wird das Wetter morgen in Hannover?

Nothing here answers that, and the server says so rather than guessing — weather
lives in [TourismMCP](../tourismmcp/README.md).
