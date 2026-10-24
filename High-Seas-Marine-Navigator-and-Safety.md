# ⚓ High-Seas Marine Navigator & Offshore Safety (Mode Pêcheur en Mer)

The **High-Seas Marine Navigator** (Tab 03 in L7OT) is an offshore navigation bridge designed for artisanal fishermen, sailing enthusiasts, and coastal navigators navigating without reliable cellular data coverage.

---

## 🧭 Offshore Nautical Instruments

1. **Rotating SVG Gyro Compass:**
   * Features a dynamic compass dial with bearing degrees ($0^\circ - 359^\circ$) and a magnetic red arrow pointing toward the nearest Moroccan refuge port.
2. **Nautical Coordinates Telemetry:**
   * **DMS Format:** Degrees, Minutes, Seconds (`DD°MM'SS.s" N/W`) conforming to international maritime charts (SHOM).
   * **Decimal Coordinates:** WGS84 coordinates with real-time GPS accuracy circle ($\pm x$ meters).
3. **Speed Over Ground (SOG):**
   * Real-time vessel speed computed in **Knots** ($1\text{ knot} = 1.852\text{ km/h}$) from device location delta.

---

## 🌊 Sovereign Maritime Zone Classifier (Dahir 1-73-211 & UNCLOS)

The engine automatically classifies the vessel's offshore position into sovereign maritime jurisdictions:
* **Territorial Waters (Eaux Territoriales):** 0 to 12 Nautical Miles from the baseline. Full Moroccan sovereignty.
* **Contiguous Zone (Zone Contiguë):** 12 to 24 Nautical Miles. Fiscal, sanitary, and immigration enforcement.
* **Exclusive Economic Zone (Zone Économique Exclusive - ZEE):** 24 to 200 Nautical Miles (over 1,000,000 km²). Sovereign rights for marine resource exploration and biological conservation.
* **International High Seas (Haute Mer):** > 200 Nautical Miles. International waters governed by IMO / UNCLOS.

---

## 🆘 MRCC Distress & VHF Canal 16 Generator

In coastal or offshore emergencies, the navigator provides an instant one-click **Mayday & Pan-Pan** broadcast formatter:
* Formats spoken distress message: `MAYDAY, MAYDAY, MAYDAY. HERE IS [VESSEL NAME]. OUR POSITION IS [LAT/LON]. SPEED [KNOTS]. WE REQUIRE IMMEDIATE MARITIME ASSISTANCE.`
* Direct emergency contact numbers:
  * **MRCC Rabat (Centre de Coordination de Sauvetage Maritime):** `+212 537 62 58 77`
  * **Gendarmerie Maritime (Secours en Mer):** `177`
  * **Protection Civile Marocaine:** `150`
