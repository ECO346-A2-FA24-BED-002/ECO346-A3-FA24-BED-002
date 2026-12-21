# ECO346 Assignment 3: Data Visualization Techniques for Economists
**Registration Number:** FA24-BED-002  
**Section:** B | **Semester:** Fall 2026  
**Focus Country:** Afghanistan (`AFG`) — row $k = ((2 - 1) \bmod 217) + 1 = 2$ of `countries.csv`

---

## Question 1: From a raw World Bank file to a world map

### 1.1 Data Cleaning & Reshape
* **Metadata join matched rows:** `17490 / 17556`
* **Economies remaining (after removing aggregates):** `217`
* **Economies with a value for 2023:** `174`

### 1.2 Join Key Comparison (out of 177 map units)
| Join Key | Map Units with a 2023 Value |
| :--- | :---: |
| `ISO_A3` | 141 |
| `ISO_A3_EH` | 143 |
| `ADM0_A3` | 142 |

### 1.3 Anti-Joins & Recoding
* **Best key used:** `ISO_A3_EH`
* **Map unit recovered:** Kosovo (recoded from `-99` to `XKX` using `ADM0_A3 == 'KOS'`)
* **Final map units with a 2023 value:** `144 / 177`

**Why `ISO_A3` misses two large countries and why many map units still have no value:**  
Natural Earth codes `ISO_A3` as `-99` for France and Norway due to overseas territories and administrative rules, so both fail to join on `ISO_A3`; `ISO_A3_EH` restores their standard codes (`FRA`, `NOR`). The remaining unmatched units lack values because they are disputed or non-reporting territories not separately listed by the World Bank (e.g., Northern Cyprus, Somaliland, Taiwan), uninhabited/remote areas (e.g., Antarctica, ATF), or countries with missing 2023 remittances data.

### 1.4 Focus Country (Afghanistan, `AFG`)
* **2023 remittances value:** No value
* **Has a map unit after join?** Yes (`True`)

### 1.5 World Map (Equal Earth Projection)
![Personal Remittances Received (% of GDP), 2023](figures/q1_remittances_2023_equal_earth.svg)

---

## Question 2: Projections change what a map says

### 2.1 Continent Share of Total Area (excluding Antarctica)
| Continent | Web Mercator (EPSG:3857) | Equal Earth (EPSG:8857) |
| :--- | :---: | :---: |
| Africa | 10.2% | 22.2% |
| Asia | 14.4% | 23.1% |
| Europe | 31.1% | 17.1% |
| North America | 34.6% | 18.1% |
| Oceania | 3.3% | 6.3% |
| Seven seas (open ocean) | 0.0% | 0.0% |
| South America | 6.4% | 13.2% |

### 2.2 Side-by-Side Projection Comparison
![Projection Comparison: Web Mercator vs Equal Earth](figures/q2_projection_comparison.svg)

### 2.3 Which projection a choropleth should use and why
A choropleth map should use an **equal-area projection like Equal Earth (EPSG:8857)** because readers judge the weight of shaded regions by their visual size. Web Mercator (EPSG:3857) greatly inflates high-latitude areas while shrinking regions near the equator: in these data, **Europe** appears to occupy **31.1%** of total land area (nearly double its true **17.1%** share in Equal Earth), whereas **Africa** drops to just **10.2%** (less than half its true **22.2%** share). Using Web Mercator exaggerates remittances in Europe and North America while visually understating Africa.

---

## Question 3: Mapping change (2013–2023)

### 3.1 Summary Statistics
* **Countries on the map with a 2013–2023 change:** `141`
* **Countries showing a fall:** `57`
* **Largest rise:** Nicaragua (`+16.34` percentage points)
* **Largest fall:** Armenia (`-13.32` percentage points)
* **Focus country (Afghanistan) change:** No change can be computed

### 3.2 Diverging Map (2013–2023 Change)
![Change in Personal Remittances Received (% of GDP), 2013–2023](figures/q3_remittances_change_2013_2023.svg)

### 3.3 Why the midpoint must be zero and scales must be symmetric
The midpoint must be **zero** because zero marks the exact divide between an increase (positive change) and a decrease (negative change) in remittances. If the two sides of the diverging color scale are not the same length, equal changes in opposite directions receive unequal color intensities—making a modest fall look as extreme as a large rise, or vice versa—and distorting how readers compare the strength of changes across countries.

---

## Repository Structure
```text
ECO346-A3-FA24-BED-002/
├── code/
│   └── assignment3_002.py
├── figures/
│   ├── q1_remittances_2023_equal_earth.svg
│   ├── q2_projection_comparison.svg
│   └── q3_remittances_change_2013_2023.svg
└── README.md
```