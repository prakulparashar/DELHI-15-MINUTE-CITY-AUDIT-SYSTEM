# Delhi 15-Minute City Audit System

**Measure walkable access to essential services across Delhi's 9 districts. No GIS software required.**

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.x-red)](https://streamlit.io/)

---

## What It Does

Calculates how far each Delhi district falls from the **15-Minute City** ideal — where every resident can walk to hospitals, schools, pharmacies, and grocery stores within 15 minutes.

**For any district + service type:**
- Average walk time to nearest facility
- % of area within 15-minute walk
- Facility gap vs. national standards
- AI-generated policy recommendations

---

## Key Findings

**No district achieves 15-Minute City compliance for hospital access:**

| District | Population | Avg Walk | 15-Min Access | Required | Found | Gap |
|----------|-----------|----------|---------------|----------|-------|-----|
| North West Delhi | 4.76M | 180 min | 0.18% | 476 | 57 | **-419** |
| South Delhi | 3.56M | 172 min | 0.05% | 356 | 41 | **-315** |
| West Delhi | 3.31M | 108 min | **1.03%** | 331 | 94 | -237 |
| New Delhi | 185K | 248 min | 0.05% | 18 | 25 | **+7** |

**New Delhi paradox:** Exceeds national standard (gap +7) yet has lowest accessibility (0.05%) — all hospitals clustered in one government zone.

---

## How It Works

1. **Fetch road network** from OpenStreetMap (OSMnx)
2. **Find facilities** (hospitals, schools, etc.) via OSM tags
3. **Run Multi-Source Dijkstra** — compute walk time from every network node to nearest facility
4. **Benchmark against standards** — MoHFW (hospitals: 1/10k), UDPFI (schools: 1/5k)
5. **Generate AI recommendations** — Llama-3.3-70B via Groq

**Architecture:**
```
Streamlit UI → app.py (orchestration) → audit_engine.py (data/compute) → OSM/Census
```

**Performance:** First audit ~30s (API fetches), subsequent audits ~2s (disk cache)

---

## Data Sources

| Data | Source | Date | Note |
|------|--------|------|------|
| Road networks | OpenStreetMap | Live (2026) | All walkable edges |
| Facilities | OpenStreetMap | Live (2026) | Under-maps informal amenities |
| Population | Census 2011 × 1.303 | Projected to 2024 | 2021 Census unpublished |
| Standards | MoHFW, UDPFI, DDA | 2015–2022 | Official Indian planning norms |

⚠️ **Temporal mismatch:** Facilities are 2026, population is 2011-based. Reported deficits are **conservative** — reality is likely worse.

---

## Features

- **Live Audit** — Run analysis, view heatmap, histogram, facility table
- **Benchmarking** — Compare multiple districts side-by-side
- **AI Chat** — Ask policy questions grounded in audit results
- **Caching** — Networks/POIs saved to disk after first fetch

---

## Limitations

1. **Population data is 2011-based** — Census 2021 unpublished, deficits likely understated
2. **OSM under-maps informal facilities** — small clinics, neighbourhood shops missing
3. **Uniform walk speed (75 m/min)** — doesn't account for age, terrain, traffic lights
4. **Missing informal paths** — alleys, shortcuts not in OSM
5. **Only 9 districts** — Shahdara/South East excluded (no baseline population)

---

## Roadmap

- [ ] Update to Census 2021 (once published)
- [ ] Ward-level granularity (272 MCD wards)
- [ ] Multi-modal access (cycling, transit)
- [ ] Longitudinal tracking
- [ ] Expand to other Indian cities

---

## Dependencies

```
streamlit        # Dashboard
osmnx            # OpenStreetMap fetching
networkx         # Graph algorithms
geopandas        # Spatial data
folium           # Interactive maps
groq             # LLM API
pandas, numpy    # Data wrangling
```

See `requirements.txt` for full list.

---

## Project Structure

```
delhi-15min-city-audit/
├── app.py                 # Streamlit dashboard
├── src/audit_engine.py    # Data + computation
├── data/                  # Cached networks & POIs
├── requirements.txt
└── README.md
```

---

## Contact

- Email: prakulparashar06@gmail.com

---


## Support This Project

If you find this tool useful:

- ⭐ **Star the repository** on GitHub
- 🐛 **Report bugs** via Issues
- 📢 **Share it** with urban planners, researchers, and journalists
- 💡 **Suggest features** or improvements
- 🤝 **Contribute code** via Pull Requests

---

**Built with ❤️ for more equitable, walkable cities.**
