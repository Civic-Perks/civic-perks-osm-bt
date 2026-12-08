# Bhutan — OpenStreetMap places and cities

The named places and the cities of **Bhutan** (BT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 6,425 places in 1 part(s) of this repository
- 1,456 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **2 cities**, **101 towns** and 1,353 smaller settlements, 1,456 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| ཐིམ་ཕུག | city | 27.4714 | 89.6337 |
| སྤ་རོ། | city | 27.4308 | 89.4130 |
| Amtse | town | 27.6879 | 91.1531 |
| Autsho | town | 27.4440 | 91.1733 |
| Bapthang | town | 27.6761 | 91.2527 |
| Barka Phai | town | 27.3437 | 91.3983 |
| Berpa | town | 27.6773 | 91.2330 |
| Beteykha | town | 27.2447 | 89.4159 |
| Beyri | town | 26.9049 | 89.5515 |
| Bondey Town | town | 27.3909 | 89.4330 |
| Chharbi | town | 27.7630 | 91.1515 |
| Chhumi | town | 27.4940 | 90.7111 |
| Chukha | town | 27.0576 | 89.5638 |
| Dagana | town | 27.0747 | 89.8787 |
| Dagapela | town | 26.9338 | 89.9579 |
| Denchi | town | 27.0175 | 91.4012 |
| Dorokha | town | 26.9975 | 89.2107 |
| Drametse | town | 27.3168 | 91.4359 |
| Gangla | town | 27.7176 | 91.2091 |
| Gangzur | town | 27.6894 | 91.1690 |
| Gedu | town | 26.9223 | 89.5239 |
| Getana | town | 26.9206 | 89.7446 |
| Goenpa Karpo | town | 27.6670 | 91.2419 |
| Gomtu | town | 26.8189 | 89.1864 |
| Gulipang | town | 27.7094 | 91.1536 |
| Gyelposhing | town | 27.2283 | 91.1976 |
| Hongtsho | town | 27.4876 | 89.7232 |
| Jaba Lingzhi | town | 27.2617 | 89.3754 |
| Jaigaon | town | 26.8549 | 89.3767 |
| Jalamzor | town | 27.7050 | 91.1475 |
| Jangphutse | town | 27.4947 | 91.6303 |
| Jigmecholing | town | 27.0066 | 90.5516 |
| Jomobjag | town | 26.9060 | 89.5283 |
| Jomotsangkha | town | 26.8948 | 92.1085 |
| Kabisa | town | 27.5415 | 89.6529 |
| Kemo | town | 27.7076 | 91.2383 |
| Khaling | town | 27.2046 | 91.6004 |
| Khema | town | 27.7230 | 91.2038 |
| Khomshar | town | 27.1378 | 90.9446 |
| Khothakpa Town | town | 27.0252 | 91.4095 |
| Khowchung | town | 27.7702 | 91.1259 |
| Kilung | town | 27.7166 | 91.1518 |
| La Ngabi | town | 27.7110 | 91.1571 |
| Lawa Taya | town | 27.6872 | 91.2255 |
| Lazukha | town | 27.2481 | 89.4039 |
| Legpa | town | 27.7301 | 91.1354 |
| Lhamozingkha (Kalikhola) | town | 26.7168 | 89.8538 |
| Lingbee | town | 27.7311 | 91.1289 |
| Lingmethang | town | 27.2610 | 91.1714 |
| Magar | town | 27.7049 | 91.1257 |
| Nganglam | town | 26.8363 | 91.2516 |
| Nimshong | town | 27.1704 | 90.9224 |
| Nomsaygan | town | 27.7193 | 91.1389 |
| Nyimshong | town | 27.7109 | 91.1600 |
| Pangkhar | town | 27.7080 | 91.2150 |
| Phaling | town | 27.6678 | 91.1833 |
| Rashigang | town | 27.2274 | 89.4400 |
| Rothpa | town | 27.7286 | 91.1406 |
| Satsam | town | 27.4615 | 89.3555 |
| Serphu | town | 27.7104 | 91.2040 |

The other 43 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
