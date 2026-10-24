# 🗺️ Moroccan Coastal GIS & Nautical Map Architecture

The **Moroccan Coastal GIS & Nautical Map** (Tab 02 in L7OT) delivers real geographic geospatial mapping across the entire **3,500 km of Moroccan coastline**, spanning from **Saïdia & Ras Kebdana** on the Mediterranean border to **Dakhla & Lagouira** along the southern Atlantic shelf.

---

## 🛰️ Multi-Layer Satellite & Bathymetric Tile Engine

The map is powered by a high-performance **Leaflet** engine integrated with interactive tactical layer toggles:

1. 🌊 **Esri Oceans & Bathymetric Depths:**
   * World Ocean Base layer rendering subsea bathymetry, marine trenches, continental shelf lines, and depth contours ($m$).
   * Ideal for artisanal fishermen and spearfishing enthusiasts tracking rocky shelves and drop-offs.
2. 🛰️ **Esri World Imagery (High-Resolution Satellite):**
   * Real satellite photography revealing port jetties, fishing darses, Marchica lagoon sandbars, and rocky inlets.
3. 🗺️ **National Geographic Physical Terrain:**
   * World physical relief maps showing coastal cliffs, estuaries, and topography.
4. 🗼 **Moroccan Nautical Lighthouses & Maritime Marks:**
   * One-click tactical overlay plotting the historic network of Moroccan lighthouses:
     * **Cap Spartel** (Strait of Gibraltar — 35.792° N, 5.923° W, White Flashing 3 every 12s)
     * **Cap Bojador** (Atlantic Sahara — 26.126° N, 14.499° W, White Flashing 3 every 15s)
     * **El Hank (Casablanca)** (Central Atlantic — 33.610° N, 7.655° W, White Flashing 3 every 15s)
     * **Cap de l'Eau (Ras Kebdana)** (Mediterranean — 35.143° N, 2.421° W, Flashing White & Red)

---

## ⚓ Documented Ports & Marine Protected Areas (AMPs)

The GIS platform pinpoints all **17 Moroccan commercial fishing ports and criées**:
* **Mediterranean:** Nador / Marchica Lagoon, Al Hoceima, Tanger Med, Tanger Ville, M'diq, Ras Kebdana.
* **Atlantic North & Centre:** Larache, Mehdia / Kénitra, Mohammedia, Casablanca, El Jadida, Safi, Essaouira.
* **Atlantic South & Sahara:** Agadir, Tan-Tan, Sidi Ifni, Laâyoune (Port La Marsa), Dakhla (Port Îlot).

### 🛡️ Marine Protected Areas (AMPs) & Biological Sanctuaries:
* **Parc National d'Al Hoceima (PNAH):** Strictly protected coastal zone for Osprey (*Pandion haliaetus*) and coral reefs.
* **Lagune de Marchica (Nador):** Ramsar marine wetland protecting juvenile fish nurseries.
* **Embouchure Oued Massa & Souss:** Coastal bird and fish breeding sanctuary.
* **Baie de Dakhla:** Shallow marine lagoon nursery for sea bass, courbine, and brown algae.

---

## 🎯 Tactical Controls
* **Instant Morocco View:** One-click reset fitting the entire 3,500 km sovereign coastline into the viewport with smooth flying transitions.
* **Live Oceanographic Popups:** Clicking any port pin displays live swell height (m), wind velocity (knots), and surface water temperature (°C) queried via Open-Meteo Marine API.
