# Rwanda — OpenStreetMap places and cities

The named places and the cities of **Rwanda** (RW), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 9,963 places in 1 part(s) of this repository
- 850 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **10 cities**, **98 towns** and 742 smaller settlements, 850 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Byumba | city | -1.5792 | 30.0678 |
| Gisenyi | city | -1.6936 | 29.2599 |
| Huye | city | -2.6053 | 29.7401 |
| Kigali | city | -1.9534 | 30.1140 |
| Kimihurura | city | -1.9574 | 30.0906 |
| Muhanga | city | -2.0845 | 29.7529 |
| Musanze | city | -1.5041 | 29.6363 |
| Nyanza | city | -2.3525 | 29.7505 |
| Rusizi | city | -2.4888 | 28.8958 |
| Rwamagana | city | -1.9512 | 30.4349 |
| Base | town | -1.6510 | 29.8824 |
| Bugarama | town | -2.6949 | 29.0073 |
| Buhanda | town | -2.2289 | 29.6622 |
| Butamwa | town | -2.0286 | 30.0246 |
| Butezi | town | -2.3486 | 30.5499 |
| Carrier | town | -1.7523 | 30.1243 |
| Cumbati | town | -2.3771 | 30.5207 |
| Cyamutara | town | -1.7770 | 30.1272 |
| Cyunuzi | town | -2.2828 | 30.5625 |
| Gahara | town | -2.3352 | 30.5043 |
| Gahengeri | town | -1.9463 | 30.2683 |
| Gakoni | town | -2.6367 | 29.0148 |
| Gasabo | town | -1.9523 | 30.1705 |
| Gaseke | town | -1.7591 | 30.1245 |
| GASIMA Town (Muyumbu sector) | town | -1.9713 | 30.2451 |
| Gasimo | town | -1.6890 | 30.1068 |
| Gatsata / Karuruma | town | -1.8964 | 30.0569 |
| Gatsibo | town | -1.5893 | 30.3979 |
| Gatuna | town | -1.4336 | 30.0151 |
| Gikonko | town | -2.4986 | 29.7726 |
| Gikoro | town | -1.9306 | 30.3317 |
| Gisagara | town | -2.6021 | 29.8338 |
| Gitwe | town | -2.2464 | 29.6893 |
| Idigiri | town | -1.7403 | 30.1283 |
| Kabarondo | town | -2.0127 | 30.5585 |
| Kabarondo | town | -2.0120 | 30.5591 |
| Kabaya | town | -1.7462 | 29.5397 |
| Kabuga | town | -1.9792 | 30.2266 |
| Kabuga Ka Musha | town | -1.9392 | 30.3254 |
| Kadobogo | town | -1.6620 | 30.0970 |
| Kaduha | town | -2.3304 | 29.5302 |
| Kajevuba | town | -1.8076 | 30.1251 |
| Karengera | town | -2.5206 | 29.0423 |
| Karondo | town | -1.9228 | 30.2741 |
| Karongi | town | -2.0701 | 29.3520 |
| Katuna | town | -1.4214 | 30.0099 |
| Kayonza | town | -1.9049 | 30.5102 |
| Kayonza | town | -1.9037 | 30.5081 |
| Kayumbo Centre | town | -2.1908 | 30.0710 |
| Kibaya | town | -2.1999 | 30.5627 |
| Kibungo | town | -2.1401 | 30.5549 |
| Kibuye | town | -2.0604 | 29.3486 |
| Kigoma | town | -2.3316 | 29.7752 |
| Kigoma | town | -1.6561 | 30.1127 |
| Kinigi | town | -1.4488 | 29.5893 |
| Marenge | town | -1.8256 | 30.0794 |
| Masaka | town | -1.9963 | 30.1920 |
| Miyove | town | -1.6127 | 29.9777 |
| Muganza | town | -2.6434 | 29.0118 |
| Mugina | town | -1.6801 | 30.1010 |

The other 48 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
