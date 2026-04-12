# Feature Map of IIT Kanpur — Handheld GNSS Survey

> **Reconnaissance Mapping of the Entire IIT Kanpur Campus Using Handheld GNSS Devices and QGIS**

[![Institute](https://img.shields.io/badge/Institute-IIT%20Kanpur-blue)](https://www.iitk.ac.in/)
[![Department](https://img.shields.io/badge/Department-Geo%20Informatics-green)]()
[![Tool](https://img.shields.io/badge/GIS-QGIS-brightgreen?logo=qgis&logoColor=white)]()
[![Device](https://img.shields.io/badge/Device-Trimble%20TDC%20600-orange)]()
[![CRS](https://img.shields.io/badge/CRS-WGS84%20%7C%20UTM%2044N-lightblue)]()
[![Scale](https://img.shields.io/badge/Map%20Scale-1%3A15000-lightgrey)]()

---

## 📍 Overview

This project presents a **reconnaissance feature map** of the IIT Kanpur campus, created during a seven-day survey camp. Using two handheld **Trimble TDC 600** GNSS devices, the team collected geospatial data for roads, buildings, gates, landmarks, temples, banks, and health facilities — all within a **6-hour field survey window**. The collected data was subsequently processed and visualized in **QGIS**.

The final map covers the entire IIT Kanpur campus at a **1:15,000 scale**, georeferenced to the **WGS 84 / UTM Zone 44N** coordinate system.

---

## 👥 Team Members

| Name | Role |
|---|---|
| Arka Dipta Sarkar | Data collection (Group 2) — Polygons & Point Features |
| Harsh Chandrakar | Data collection (Group 2) — Polygons & Point Features |
| Ashis Aryal | Data collection (Group 1) — Roads & Gates |
| Yuvraj Singh | Data collection (Group 1) — Roads & Gates |

---

## 🗺️ Map Preview

![Feature Map of IIT Kanpur](Reconnaissance_map_of_IIT_Kanpur_Campus/iitk_map_corrected.png)

> *Feature Map of IIT Kanpur campus — Scale 1:15000, WGS 84 / UTM Zone 44N*

---

## 📊 Features Mapped

| Feature Type | Symbol | Count |
|---|---|---|
| Landmarks | 🟠 Circle | 42 |
| Gates | 🔴 Diamond | 35 |
| Temples | ☐ Square | 9 |
| Banks | 🔵 Diamond | 6 |
| Health Related | ⊕ Cross-circle | 2 |
| Roads | Brown line | All campus roads |
| Buildings / Polygons | Pink fill | Major structures |

---

## 🛰️ Equipment & Setup

| Parameter | Value |
|---|---|
| **Device** | Trimble TDC 600 (×2) |
| **OS** | Android-based |
| **Job Name** | SCG2 |
| **Coordinate System** | WGS 84 |
| **Projection** | UTM Zone 44N |
| **Satellite Count** | 20–22 |
| **PDOP** | 0.9–1.3 |
| **HRMS** | 1–3 m |
| **VRMS** | 1–5 m |
| **Feature Types** | Points, Lines, Polygons |

---

## 🔁 Methodology

### Field Data Collection

The team was split into two groups for parallel data acquisition:

**Group 1 — Roads & Gates**
- Activated road recording (line feature) mode
- Cycled along the campus boundary and all internal roads
- Recorded key point features: department entrances and gates

**Group 2 — Buildings & Landmarks**
- Walked around building edges in closed loops to record polygon features
- Used point features for shops, parking zones, temples, banks, and other landmarks

**Point Feature Protocol**
- Coordinates averaged over **10 seconds** per point for improved accuracy
- Photos captured at each point for visual reference

**Data Export**
- All collected data exported to **Google Drive** for post-processing

### QGIS Processing

```
Field Data (Trimble TDC 600)
        ↓
Export to Google Drive (.shp / .csv)
        ↓
Import into QGIS
        ↓
Coordinate System Assignment (WGS 84 / UTM 44N)
        ↓
Layer Styling (Points / Lines / Polygons)
        ↓
Map Composition (Legend, Scale Bar, North Arrow)
        ↓
Export → PDF + PNG (1:15000)
```

---

## 📁 Repository Structure

```
📦 iitk-gnss-campus-map
├── 🗂️ 673_QGIS_project_map_iitk.qgz      # QGIS project file
├── 🖼️ iitk_map_corrected.png              # Final map (PNG)
├── 📄 iitk_map_corrected.pdf              # Final map (PDF, print-ready)
├── 📄 Simple_Report.txt                   # Field survey report
└── 📄 README.md
```

---

## 🛠️ Software & Tools

| Tool | Purpose |
|---|---|
| **QGIS** | GIS data processing, layer styling, map layout |
| **Trimble TDC 600** | Field data collection |
| **Google Drive** | Data transfer from device to desktop |
| **UTM Zone 44N / WGS 84** | Coordinate reference system |

---

## 🚀 Getting Started

### Prerequisites

- [QGIS](https://qgis.org/en/site/forusers/download.html) (version 3.x or later)

### Open the Project

```bash
git clone https://github.com/<your-username>/iitk-gnss-campus-map.git
cd iitk-gnss-campus-map
```

Then open `673_QGIS_project_map_iitk.qgz` directly in QGIS:

```
File → Open Project → 673_QGIS_project_map_iitk.qgz
```

> **Note:** If layer paths are broken after cloning, use QGIS's *Handle Unavailable Layers* dialog to re-link the data files.

---

## 📌 Coordinate Reference System

| Property | Value |
|---|---|
| Datum | WGS 84 |
| Projection | Universal Transverse Mercator (UTM) |
| Zone | 44N |
| EPSG Code | EPSG:32644 |
| Units | Meters |

---

## 🏛️ Institution

**Department of Geo Informatics**
**Indian Institute of Technology Kanpur (IIT Kanpur)**
Kanpur, Uttar Pradesh, India

---

*This project was conducted as part of a survey camp exercise under the M.Tech Geo Informatics program at IIT Kanpur.*
