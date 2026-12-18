# Sentinel-2 | Vegetation, water and building candidates

Explore a selected area on a Leaflet map, request Sentinel-2 surface reflectance through Sentinel Hub and compare the resulting spectral indices. A separate YOLOv8 experiment highlights possible buildings.

[Example outputs](saved_results/) · [Processing code](sentinel_api_and_detections.py) · [FastAPI routes](app.py) · [Map](map.html)

| Natural colour | Vegetation | Water |
| --- | --- | --- |
| ![RGB](saved_results/Original%20Unprocessed%20RGB%20Satellite%20Image.png) | ![NDVI](saved_results/NDVI%20-%20Normalised%20Difference%20Vegetation%20%20Index.png) | ![NDWI](saved_results/NDWI%20-%20Normalised%20Difference%20Water%20Index.png) |

## Run locally

```bash
git clone https://github.com/CheriaMehdi/Satellite-Imagery-Analysis-Pipeline-Python.git
cd Satellite-Imagery-Analysis-Pipeline-Python
python -m pip install fastapi uvicorn python-multipart numpy matplotlib sentinelhub opencv-python ultralytics ipyleaflet ipython
```

Configure Sentinel Hub OAuth credentials using the environment variables `SH_CLIENT_ID` and `SH_CLIENT_SECRET` or your local Sentinel Hub configuration. Keep secrets outside the repository. Use a trusted copy of `yolov8_building_detection_saved_weights.pt` in the project root.

```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Open [the local map](http://127.0.0.1:8000/) and select a small area. Processing requests consume Sentinel Hub quota. The API serves images from `saved_results/`. Runs reuse filenames, so copy any results you want to retain before processing another area.

## Reading the outputs

- **NDVI** compares near-infrared and red reflectance to highlight vegetation.
- **NDWI** compares green and near-infrared reflectance to highlight open water.
- **NBR** uses near-infrared and shortwave infrared reflectance. Interpreting a change requires comparable observations.
- **Building candidates** require visual inspection. Individual buildings can occupy just a few pixels. Tiling cannot recover missing spatial detail.



## Example area and input bands

The project retrieves **Sentinel-2 L2A imagery** using the **Copernicus Sentinel Hub API**.

### 🛰 **Satellite Bands Used**
| Band  | Wavelength (nm) | Resolution | Use Case |
|--------|----------------|-------------|------------------------------------------------|
| **B2 (Blue)** | 490 | 10m | Water bodies, land cover classification |
| **B3 (Green)** | 560 | 10m | Vegetation health monitoring |
| **B4 (Red)** | 665 | 10m | Vegetation detection (NDVI) |
| **B8 (NIR)** | 842 | 10m | Vegetation & crop health |
| **B11 (SWIR)** | 1610 | 20m | Soil & moisture detection |

📍 **Region Used:** *Le Creusot, France*  
[4.397836, 46.7946465, 4.4203335, 46.80950475]


---

## Project links

[Recorded demo](https://docs.google.com/file/d/1Gy1vpioK7bMfWgAd-zFmzuYRSgzb8GRv/preview) · [Related project referenced in the original setup](https://github.com/osama-fawad/satellite-imaging-project)
