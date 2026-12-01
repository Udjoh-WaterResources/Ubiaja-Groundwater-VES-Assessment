# Ubiaja Groundwater Potential: Integrated Dar-Zarrouk & GIS-AHP Modeling

## 📌 Project Overview
Groundwater exploration in the elevated Ishan plateau (Anambra Basin, Nigeria) is hindered by high borehole failure rates and complex lithostratigraphy. This project integrates Vertical Electrical Sounding (VES) geophysics, Dar-Zarrouk parameter derivation, and Geographic Information System (GIS) multi-criteria decision analysis (AHP) to delineate high-potential groundwater zones. 

## 🛠️ Technical Stack
*   **Geophysics Inversion:** ZondIP1D
*   **Spatial Interpolation & Mapping:** QGIS (IDW, Raster Calculator, DEM processing)
*   **Data Analysis:** Python / Excel (Dar-Zarrouk calculations)
*   **Statistical Weighting:** Analytical Hierarchy Process (AHP)

## ⚙️ Methodology
1.  **Geophysical Data:** Inverted 14 georeferenced VES stations to obtain true aquifer resistivity, thickness, and depth.
2.  **Dar-Zarrouk Parameters:** Calculated Transverse Resistance (\(T_r\)) and Longitudinal Conductance (\(S\)) to evaluate aquifer transmissivity potential and natural protective capacity.
3.  **GIS Spatial Modeling:** Interpolated subsurface parameters using IDW. Extracted surface slope and drainage density from a 30m SRTM DEM. 
4.  **AHP Weighting:** Assigned weights to 6 thematic layers (Consistency Ratio = 1.99%) and combined them in the QGIS Raster Calculator to generate the Groundwater Potential Zone (GWPZ) map.

## 📊 Key Results & Visuals

### 1. Groundwater Potential Zonation (GWPZ)
![GWPZ Map](Figure_4_GWPZ_Map.jpeg)
*Spatial distribution of groundwater potential. High and Very High potential zones cluster around thick sand corridors (VES 12, 13, 1, and 10).*

### 2. Dar-Zarrouk Parameter Maps
![Dar Zarrouk Maps](Figure_3_DarZarrouk_Maps.jpeg)
*(Left) Aquifer Transverse Resistance (\(T_r\)) showing thick sand packages. (Right) Overburden Longitudinal Conductance (\(S_{ov}\)) showing poor natural protection against surface contaminants.*

## 💡 Conclusion & Recommendations
*   **Actionable Siting:** Future boreholes should target the central-western and southeastern corridors identified as Very High potential zones.
*   **Vulnerability Warning:** Because the overburden has poor protective capacity (\(S_{ov} < 0.1 \Omega^{-1}\)), strict wellhead sanitary protection zones are required to prevent contamination from agricultural runoff and septic systems.
