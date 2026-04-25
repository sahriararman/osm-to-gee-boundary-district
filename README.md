# 🌍 Cumilla District Boundary using OSM + Google Earth Engine

## 📌 Project Overview
This project extracts the **Cumilla District boundary** from OpenStreetMap (OSM), converts it into a format compatible with Google Earth Engine (GEE), and visualizes it on an interactive map.

It removes the need for manual shapefiles and allows direct access to administrative boundaries using online geospatial data.

---

## 🎯 Features
- Fetch district boundary from OpenStreetMap automatically
- Convert GeoDataFrame to Google Earth Engine geometry
- Visualize boundary using interactive map
- Handle multi-polygon geometries safely
- Export map output for GitHub documentation

---

## 🧰 Tools & Libraries
- osmnx (OSM data extraction)
- geopandas (spatial data handling)
- earthengine-api (Google Earth Engine)
- geemap (interactive mapping)
- json (geometry conversion)

---

## ⚙️ Installation
Install required packages:

```bash
pip install osmnx geopandas geemap earthengine-api
```

---

## 🔐 Google Earth Engine Setup
Run authentication once:

```python
import ee

ee.Authenticate()
ee.Initialize(project='your-project-id')
```

---

## ▶️ How to Run

### 1. Load Cumilla Boundary from OSM
```python
import osmnx as ox

place_name = "Cumilla District, Bangladesh"
aoi_gdf = ox.geocode_to_gdf(place_name)
```

### 2. Convert to GEE Geometry
```python
import ee, json

aoi_gdf = aoi_gdf.to_crs(epsg=4326)
geojson = json.loads(aoi_gdf.geometry.to_json())
cumilla = ee.Geometry(geojson['features'][0]['geometry'])
```

### 3. Visualize Map
```python
import geemap

minx, miny, maxx, maxy = aoi_gdf.total_bounds

Map = geemap.Map(center=[(miny+maxy)/2, (minx+maxx)/2], zoom=9)
Map.addLayer(cumilla, {'color': 'green'}, 'Cumilla')
Map
```

---

## 📤 Export Output (Optional)
Save map image for documentation:

```python
Map.to_image('screenshots/map_preview.png')
```

---

## 📁 Project Structure
```
project-folder/
│── main.py
│── README.md
│── requirements.txt
│── screenshots/
│     └── map_preview.png
```

---

## 📌 Output
- Interactive map of Cumilla District
- Boundary extracted directly from OSM
- Ready for GIS analysis in Google Earth Engine

---

## ⚠️ Notes
- Internet required for OSM data fetching
- Place name must match OSM naming convention
- Some districts may return multiple polygons (handled using dissolve)

---

## 🚀 Future Improvements
- Add multiple district support
- Export shapefile/GeoJSON automatically
- Integrate NDVI / flood analysis in GEE
- Build full Bangladesh district dashboard

---

## 👤 Author
GIS
