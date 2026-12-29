# How far is Tel Aviv's light rail from the train?

**Only 6 of the Red Line's 34 stops are within an 800-meter walk, about 10 minutes, of an intercity train station.**

![Walking distance from each Red Line stop to the nearest intercity train station](corrected_distances.png)

**[Read the article](https://sadiegberg.github.io/israel-transit-analysis/)**, with an interactive map of every stop.

## Why I made this

When I lived in central Tel Aviv, catching a train to Jerusalem began with a walk to HaShalom station. It took about 30 minutes and felt like much more. The alternative was the bus, and I never knew if it would come on time or have room.

The Red Line, the city's light rail, was no shortcut, because I didn't live near its route. That made me wonder about the people who do live beside it:

> **How well does Tel Aviv's light rail connect residents to intercity train stations, and which stops leave riders most underserved?**

## What I found

- **Well connected:** Abba Hillel, Arlozoroff, Shaul HaMelech and Yehudit sit in a row in the center. The other two are Kiryat Aryeh and HaBesht.
- **Typical stop:** the median walk is about 1.8 km, roughly 22 minutes at a steady pace.
- **Longest walks:** Petah Tikva's seven street-level stops, at roughly 2.2 to 3.6 km.
- **A second gap:** northern Jaffa, from Elifelet to Bloomfield Stadium, at roughly 2.2 to 2.6 km.
- **Maps can mislead:** the walking route is typically about 36% longer than the straight line.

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

## What it means

Most stops are not within easy walking distance of an intercity train, so many trips need another leg: a bus, or a ride to one of the few stops that connect well. Petah Tikva and northern Jaffa are sensible places to look first for better feeder buses, more direct footpaths or future connections.

A second light rail line, the Purple Line, is under construction. It is planned to reach the Savidor Center and HaHagana train stations, with [opening planned for mid-2028](https://www.nadlancenter.co.il/article/16117). It is not part of this analysis.

## How I measured it

1. **Stops:** all 34 Red Line stops. Underground stations are measured from every entrance in the Ministry of Transport's data, and street-level stops from the platform.
2. **Coordinates:** the entrance file uses Israel's national grid (ITM, EPSG:2039) and the stations file uses standard latitude and longitude (WGS84, EPSG:4326). I converted the first to match the second with `pyproj`.
3. **Checking locations:** I compared station coordinates with known places, for example confirming that `32.073348, 34.793203` is HaShalom station.
4. **Distance:** for each stop, the shortest walking route to any intercity station, whatever city it is in. The straight-line distance is kept for comparison.

### Limits

- **Distances are approximate.** A second walking router (Valhalla) picked the same six stops. Its distances mostly agreed within about 20%, but differed more on some short walks.
- **Times are optimistic.** They assume a steady 80 meters a minute with no stops, so real walks will often take longer.
- **Each train station is a single point** in the source data, not a set of entrances.
- **This measures walking only.** It does not count buses, or riding the Red Line to a better-connected stop and changing there.

### Correction (December 2026)

An earlier version said 3 of 10 stations were within 800 m and that Gesher Em HaMoshavot (Em HaMoshavot Bridge) was about 4 km from intercity rail. It compared stops only with train stations inside the city of Tel Aviv, covered only the 10 underground stations, and used straight-line distances. That stop is about 2.6 km away on foot, or 1.6 km in a straight line.

## Run it yourself

```bash
pip install pandas matplotlib pyproj notebook
jupyter notebook analysis.ipynb
```

The walking distances are saved in the repo, so the notebook runs without calling the routing service. Delete `walking_distances.csv` to fetch fresh ones.

| File | What it is |
|---|---|
| `analysis.ipynb` | The full analysis |
| `docs/index.html` | The article |
| `corrected_results.csv` | The result for each stop |
| `corrected_distances.png` | The chart above |
| `walking_distances.csv` | Saved walking distances |
| `lrt_stations.csv` | Light rail entrances |
| `train_stations.csv` | Bus, light rail and train stations |

## Data sources

- Israel Ministry of Transport: [light rail stations](https://data.gov.il/datasets/ministry_of_transport/lrt_stat) and [bus, light rail and train stations](https://data.gov.il/datasets/ministry_of_transport/bus_stops)
- Stop names and walking routes: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), with routes from the public [OSRM foot router](https://routing.openstreetmap.de)

**Tools:** Python, pandas, matplotlib, pyproj, Jupyter Notebook

## Author
Sadie Greenberg | [LinkedIn](https://www.linkedin.com/in/sgbrg) | 
[Email](mailto:sadieagberg@gmail.com)
