# California EV charging stations by city and Orange County ZIP code (AFDC, November 2026)

How many EV charging stations and ports every California city has, split into Level 1, Level 2 and DC fast, with the connector types offered (J1772, CCS1, Tesla/NACS, CHAdeMO) and the main network - plus a ZIP-code table for Orange County. Built from the U.S. Department of Energy Alternative Fuels Data Center station list.

- **Dataset page:** https://www.irvineautosales.com/tools/california-ev-charging-stations-by-city/
- **Publisher:** Irvine Used Cars (irvineautosales.com), Irvine, California
- **Source:** U.S. Department of Energy, Alternative Fuels Data Center (AFDC) Station Locator - https://afdc.energy.gov/stations/
- **Source data as of / retrieved:** AFDC station list downloaded 2026-11-28 / retrieved 2026-11-28
- **Coverage:** All available EV charging stations in California (public and private); ZIP table for Orange County
- **License of this processed dataset:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) - please credit "Irvine Used Cars, irvineautosales.com" and link to the dataset page.
- **License of the source:** U.S. federal government data (DOE/AFDC), publicly available; cite the AFDC Station Locator

## Files

- `california-ev-charging-by-city-2026-11.csv` - 874 rows, 57 KB
- `california-ev-charging-by-city-2026-11.json` - 874 rows, 301 KB
- `orange-county-ev-charging-by-zip-2026-11.csv` - 91 rows, 6 KB
- `orange-county-ev-charging-by-zip-2026-11.json` - 91 rows, 32 KB
- `build_dataset.py` + `common.py` - the scripts that download the official source files and rebuilds everything (Python 3, standard library only).

## Data dictionary

### `california-ev-charging-by-city-2026-11.csv` / `.json`

| Column | Description |
|---|---|
| `city` | City as written in the AFDC station address (title case). |
| `county` | California county, assigned from the station ZIP code (U.S. Census 2020 ZCTA-county file, largest land share). Blank if the ZIP could not be matched. |
| `stations` | Number of available EV charging stations (AFDC status "E"), public and private. |
| `public_stations` | Stations with public access. |
| `total_ports` | Level 1 + Level 2 + DC fast charging ports (EVSE ports). |
| `level1_ports` | Level 1 (120 V) ports. |
| `level2_ports` | Level 2 (208-240 V AC) ports. |
| `dc_fast_ports` | DC fast charging ports. |
| `stations_with_dc_fast` | Stations that have at least one DC fast port. |
| `stations_j1772` | Stations offering the J1772 (Level 2) connector. |
| `stations_ccs1` | Stations offering the CCS1 (J1772 Combo) DC connector. |
| `stations_nacs_tesla` | Stations offering the Tesla / NACS (J3400) connector. |
| `stations_chademo` | Stations offering the CHAdeMO DC connector. |
| `opened_2025_or_later` | Stations whose AFDC open date is January 1, 2025 or later. |
| `top_network` | Charging network with the most stations in that city/ZIP (e.g. ChargePoint Network, Tesla, Non-Networked). |

### `orange-county-ev-charging-by-zip-2026-11.csv` / `.json`

| Column | Description |
|---|---|
| `zip` | 5-digit ZIP code of the station address. |
| `city` | City as written in the AFDC station address (title case). |
| `stations` | Number of available EV charging stations (AFDC status "E"), public and private. |
| `public_stations` | Stations with public access. |
| `total_ports` | Level 1 + Level 2 + DC fast charging ports (EVSE ports). |
| `level1_ports` | Level 1 (120 V) ports. |
| `level2_ports` | Level 2 (208-240 V AC) ports. |
| `dc_fast_ports` | DC fast charging ports. |
| `stations_with_dc_fast` | Stations that have at least one DC fast port. |
| `stations_j1772` | Stations offering the J1772 (Level 2) connector. |
| `stations_ccs1` | Stations offering the CCS1 (J1772 Combo) DC connector. |
| `stations_nacs_tesla` | Stations offering the Tesla / NACS (J3400) connector. |
| `stations_chademo` | Stations offering the CHAdeMO DC connector. |
| `opened_2025_or_later` | Stations whose AFDC open date is January 1, 2025 or later. |
| `top_network` | Charging network with the most stations in that city/ZIP (e.g. ChargePoint Network, Tesla, Non-Networked). |

## Method and caveats

- Only stations AFDC marks as available (status E). Planned (P) and temporarily unavailable (T) stations are excluded.
- Includes private stations (fleet/workplace); use public_stations for what a driver can use.
- Connector columns count stations that offer the connector, not individual ports; a station can offer several connectors.
- City names are as written in station addresses; a few neighborhoods appear as their own city (e.g. mailing-address names).
- County comes from the ZIP code via the U.S. Census ZCTA-county relationship file; ZIPs that span counties go to the county with the largest land share.

## Key findings (computed from this release)

1. AFDC lists 21,864 available public and private EV charging stations in California with 80,722 charging ports (59,723 Level 2, 20,281 DC fast, 718 Level 1); 76 more are planned and 341 temporarily unavailable.
2. Level 2 is 74.0% of all ports; DC fast is 25.1%.
3. Of 2,867 California stations with DC fast charging, 2,146 (74.9%) offer CCS1 and 1,141 (39.8%) offer the Tesla/NACS plug.
4. Orange County has 2,232 stations and 6,459 ports (1,518 DC fast) - 8.0% of the state's ports.
5. Irvine alone has 807 stations and 1,893 ports (159 DC fast), ranking #5 among California cities by total ports.
6. 5,492 of the available stations (25.1%) list an open date in 2025 or later.
7. OC cities with the most DC fast ports: Anaheim (187), Irvine (159), Santa Ana (141), Tustin (120), Costa Mesa (115).

## How to cite

Irvine Used Cars (2026). *California EV charging stations by city and Orange County ZIP code (AFDC, November 2026)* (release 2026-11-28). Based on U.S. Department of Energy, Alternative Fuels Data Center (AFDC) Station Locator. https://www.irvineautosales.com/tools/california-ev-charging-stations-by-city/

This dataset is provided as-is for information; it is not legal, tax or safety advice. Always confirm with the official source.
