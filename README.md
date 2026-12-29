# Tel Aviv Light Rail Connectivity Analysis

## Project Overview

This project analyzes the connectivity between Tel Aviv's existing light rail network and Israel's intercity train stations, using geospatial data from Israel's Ministry of Transport.

The research question guiding this analysis:

> **"How well does the current Tel Aviv light rail network connect residents to intercity train stations, and which stations leave riders most underserved?"**

This question was born from a personal frustration: Living near the Red Line but still facing a long walk to reach HaShalom station for intercity travel to Jerusalem. The goal was to determine whether this is an isolated experience or a systemic issue across the network.

---

## Data Sources

- **Light Rail Stations:** [Israel Ministry of Transport - LRT Stations (Existing & Planned)](https://data.gov.il/datasets/ministry_of_transport/lrt_stat)
  - Existing and planned light rail stations across Israel
  - Coordinates in ITM (Israeli Transverse Mercator) format - converted to WGS84 (standard lat/long) for analysis

- **Transit Stations Reference File:** [Israel Ministry of Transport — Bus, LRT & Rail Stations](https://data.gov.il/datasets/ministry_of_transport/bus_stops)
  - Spatial reference file containing bus stops, light rail, and Israel Railways stations
  - Coordinates already in WGS84 format
  - Used to extract intercity Israel Railways stations in the Tel Aviv metro area, and all 34 Red Line stops

- **OpenStreetMap:** stop names and walking routes, © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
  - Routes come from the public [OSRM foot router](https://routing.openstreetmap.de)

---

## Geospatial Methodology

A challenge I found in this project was working with two datasets that used **different coordinate systems**:

- The light rail station dataset used **ITM (EPSG:2039)**, Israel's national coordinate system
- The intercity train station dataset used **WGS84 (EPSG:4326)**, the standard latitude/longitude system used globally

To verify station locations and confirm data accuracy, coordinates were **reverse geocoded** using the `geopy` library: converting raw coordinate pairs into real-world addresses. This allowed cross-referencing against known station names (e.g., confirming that coordinates `32.073348, 34.793203` corresponded to HaShalom station by pasting them into Google Maps).

After verifying the data, ITM coordinates were converted to WGS84 using the `pyproj` library, enabling consistent distance calculations across both datasets.

For each stop, the analysis finds the train station with the shortest **walking route**, whatever city it is in. Underground stations are measured from every mapped entrance, and the straight-line (geodesic) distance is kept for comparison.

---

## Tools Used

- Python, pandas, matplotlib — data loading, cleaning, and visualization
- `pyproj` - coordinate system conversion (ITM → WGS84) and straight-line distance
- OSRM - walking routes
- `geopy` — reverse geocoding for station verification
- Jupyter Notebook

---

## Key Finding

**Only 6 of the Red Line's 34 stops are within a 10-minute walk (800 meters) of an intercity train station.**

![Walking distance from each Red Line stop to the nearest intercity train station](corrected_distances.png)

- **Well connected:** Abba Hillel, Arlozoroff, Shaul HaMelech and Yehudit in central Tel Aviv, plus Kiryat Aryeh and HaBesht.
- **Typical stop:** the median walk is about 1.8 km, roughly 22 minutes.
- **Longest walks:** the Petah Tikva end of the line, at roughly 3 to 3.6 km from the last stop.
- **A second gap:** the Jaffa area, from Elifelet to Bloomfield Stadium, at roughly 2 to 2.6 km.

<details>
<summary>All 34 stops, north-east to south</summary>

| Red Line stop | Nearest intercity station on foot | Walk | Within 800 m |
|---|---|---|---|
| Petah Tikva CBS | Petah Tikva Kiryat Aryeh | 3.6 km |  |
| Pinsker | Petah Tikva Kiryat Aryeh | 3.3 km |  |
| Krol | Petah Tikva Kiryat Aryeh | 2.9 km |  |
| Dankner | Petah Tikva Kiryat Aryeh | 2.6 km |  |
| Beilinson | Petah Tikva Kiryat Aryeh | 2.4 km |  |
| Shaham | Petah Tikva Kiryat Aryeh | 2.2 km |  |
| Shenkar | Petah Tikva Kiryat Aryeh | 2.6 km |  |
| Kiryat Aryeh | Petah Tikva Kiryat Aryeh | 0.3 km | ✓ |
| Em HaMoshavot Bridge | Petah Tikva Kiryat Aryeh | 2.6 km |  |
| Aharonovich | Bnei Brak | 2.2 km |  |
| Ben Gurion | Bnei Brak | 2.1 km |  |
| Bialik | Tel Aviv Savidor Center | 1.6 km |  |
| Abba Hillel | Tel Aviv Savidor Center | 0.5 km | ✓ |
| Arlozoroff | Tel Aviv Savidor Center | 0.5 km | ✓ |
| Shaul HaMelech | Tel Aviv HaShalom | 0.5 km | ✓ |
| Yehudit | Tel Aviv HaShalom | 0.6 km | ✓ |
| Carlebach | Tel Aviv HaShalom | 1.5 km |  |
| Allenby | Tel Aviv HaHagana | 1.5 km |  |
| Elifelet | Tel Aviv HaHagana | 2.5 km |  |
| Shalma | Tel Aviv HaHagana | 2.6 km |  |
| Bloomfield Stadium | Holon Wolfson | 2.2 km |  |
| Ehrlich | Holon Wolfson | 1.7 km |  |
| Isakov | Holon Wolfson | 1.1 km |  |
| HaBesht | Holon Wolfson | 0.7 km | ✓ |
| Mahrozet | Holon Wolfson | 1.1 km |  |
| HaAtzma'ut | Holon Wolfson | 1.8 km |  |
| Rothschild | Holon Wolfson | 2.4 km |  |
| Jabotinsky | Bat Yam Yoseftal | 2.3 km |  |
| Balfour | Bat Yam Yoseftal | 1.9 km |  |
| Binyamin | Bat Yam Yoseftal | 1.5 km |  |
| Yoseftal | Bat Yam Yoseftal | 1.1 km |  |
| Kaf Tet BeNovember | Bat Yam Yoseftal | 1.6 km |  |
| HeAmal | Bat Yam Komemiyut | 1.4 km |  |
| HaKomemiyut | Bat Yam Komemiyut | 1.5 km |  |

</details>

### Limits

- Distances are approximate. A second walking router (Valhalla) picked the same six stops within 800 m and mostly agreed within about 20%, but differed more on some short walks.
- Each train station is a single point in the source data, not a set of entrances.
- This measures walking only. It does not count buses, or riding the Red Line to a better-connected stop and changing there.

### Correction (December 2026)

An earlier version said 3 of 10 stations were within 800 m and that Gesher Em HaMoshavot was about 4 km from intercity rail. That version compared stops only with train stations inside the city of Tel Aviv, covered only the 10 underground stations, and used straight-line distances. Gesher Em HaMoshavot is about 2.6 km away on foot (1.6 km in a straight line).

---

## Business / Planning Implication

Most Red Line stops are not within easy walking distance of intercity rail, so many riders need another leg to reach a train: a bus, a longer walk, or a ride to one of the few stops that connect well. The Petah Tikva end and the Jaffa section are the places to look first for better feeder buses, walking routes or future connections.

---

## Project Structure

```
israel-transit-analysis/
│
├── README.md                        ← You are here
├── analysis.ipynb                   ← Full Jupyter Notebook with code and findings
├── lrt_stations.csv                 ← Light rail entrances (Ministry of Transport)
├── train_stations.csv               ← Bus, light rail and train stations (Ministry of Transport)
├── walking_distances.csv            ← Saved walking distances, so the notebook runs offline
├── corrected_results.csv            ← Result for each stop
└── corrected_distances.png          ← Chart
```

---

## About

This project was built as part of a data analytics portfolio to demonstrate my skills in geospatial data analysis, coordinate system conversion, distance calculations, and business-oriented storytelling with real-world public transit data.

## Tools Used
Python · Pandas · Matplotlib · Jupyter Notebook

## Author
Sadie Greenberg | [LinkedIn](https://www.linkedin.com/in/sgbrg) | 
[Email](mailto:sadieagberg@gmail.com)
