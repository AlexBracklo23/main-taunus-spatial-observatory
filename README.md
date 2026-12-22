
# Main-Taunus Spatial Observatory

[![Live Demo](https://img.shields.io/badge/Live_Demo-Explore_Platform-00897B?style=for-the-badge)](https://mtk-spatial-observatory.vercel.app/)

**Geospatial Analytics | Digital Twins | Urban Intelligence | Smart Cities**

An independent geospatial analytics platform and interactive 3D digital twin of the Main-Taunus district, located in the Frankfurt metropolitan region, Germany.

The project combines open geospatial data, spatial statistics, machine learning and interactive 3D visualization to explore urban infrastructure, environmental conditions, accessibility and regional development.

---

## Project Overview

Cities and regions generate large amounts of spatial data. However, these datasets are often fragmented across government portals, statistical databases and geographic information systems.

The Main-Taunus Spatial Observatory brings these datasets together in a unified analytical and interactive environment.

The objective is to demonstrate how open data and modern spatial technologies can support evidence-based urban planning, infrastructure development, climate adaptation and regional decision-making.

The project was developed as an independent, AI-assisted personal initiative.

---

## Interactive Platform

The platform consists of three complementary components:

### Regional Analytics Dashboard

An interactive dashboard providing demographic, socioeconomic, environmental, infrastructure and energy indicators across the 12 municipalities of the Main-Taunus district.

### Spatial Map Explorer

An interactive geographic interface for exploring neighbourhood-level indicators, comparing spatial inequalities and identifying local patterns beyond municipal averages.

### 3D Digital Twin

An interactive three-dimensional representation of the district, combining official building geometries, elevation models, data-derived vegetation, roads and environmental analysis.

The digital twin enables users to explore the region from a district-wide perspective down to individual buildings and streets.

**Live demonstration:** [Launch the Main-Taunus Spatial Observatory](https://mtk-spatial-observatory.vercel.app/)

---

## Project at a Glance

| Indicator | Result |
|---|---:|
| Study area | 222.36 km² |
| Municipalities | 12 |
| Population represented in the analysis | 236,961 |
| Population reference year | 2022 |
| Populated 100 m grid cells | 4,924 |
| Integrated master-grid datasets | 18 |
| Master-grid attributes | 100 |
| Official LoD2 building footprint records | 146,536 |
| Data-derived tree candidates | 744,298 |
| Official terrain source resolution | 1 m |
| Modelled surface temperature resolution | 10 m |
| Estimated rooftop solar capacity | 1,348 MWp |

---

## Analytical Modules

### 1. Urban Accessibility and Mobility

Analysis of access to essential everyday services using pedestrian network analysis.

- Public transport accessibility
- Railway and bus station accessibility
- Supermarket accessibility
- Schools and kindergarten accessibility
- Pharmacy accessibility
- Electric vehicle charging infrastructure
- 15-minute accessibility assessment

The analysis uses approximately 70,000 walking-network segments to estimate accessibility beyond simple straight-line distances.

Approximately 38.6% of the population represented in the analysis can reach all six selected everyday service categories within 15 minutes under the applied network assumptions.

### 2. Demographic and Socioeconomic Analysis

Spatial analysis of population and socioeconomic characteristics using census-based geographic grids.

Indicators include:

- Population density
- Average age
- Household size
- Residential floor space
- Rental prices
- Employment
- Commuting patterns
- Municipal economic characteristics

### 3. Urban Climate and Surface Heat Islands

Assessment of spatial temperature patterns and their relationship with urban morphology, vegetation and land-cover characteristics.

The analytical workflow combines:

- Satellite-derived land surface temperature
- Vegetation indices
- Tree canopy candidates
- Impervious surface density
- Building density and height
- Terrain elevation and slope
- Detailed surface classification

A machine-learning workflow was developed to estimate surface temperature patterns at a 10 m spatial resolution.

Linear regression, random forest and gradient boosting models were compared using spatial cross-validation.

Gradient boosting achieved the strongest performance.

| Validation metric | Result |
|---|---:|
| Spatial cross-validation R² | 0.939 |
| Spatial cross-validation RMSE | 1.02°C |
| Spatial cross-validation MAE | 0.75°C |
| Calibration scale | 120 m |
| Model output resolution | 10 m |

A separate scale-transfer experiment from 480 m to 120 m improved RMSE by approximately 41.5% relative to a uniform coarse-resolution baseline.

These results demonstrate the potential of statistical spatial downscaling. The 10 m estimates are modelled land surface temperatures, not direct thermal measurements or real-time air temperatures.

The cross-validation metrics apply to the calibration scale and do not constitute independent validation at 10 m.

### 4. Environmental Exposure and Climate Risk

Spatial assessment of environmental conditions and potentially exposed populations.

- Flood hazard scenarios
- Residential surface heat exposure
- Railway noise exposure
- Combined environmental exposure
- Green-space accessibility
- Vegetation coverage
- Surface imperviousness

The dashboard combines individual exposure indicators to identify areas where multiple environmental challenges overlap.

Flood layers represent mapped hazard scenarios rather than real-time flood forecasts.

### 5. Renewable Energy Potential

Assessment of rooftop photovoltaic potential using official three-dimensional roof geometries and solar radiation data.

The methodology considers:

- Roof orientation
- Roof inclination
- Solar irradiation
- Potentially suitable roof area
- Estimated photovoltaic capacity
- Potential annual electricity generation

| Indicator | Estimated potential |
|---|---:|
| Assessed roof surfaces | 279,996 |
| Suitable roof surfaces | 196,190 |
| Potentially usable roof area | 6.74 km² |
| Estimated PV capacity | 1,348 MWp |
| Estimated annual electricity generation | 1,247 GWh |

These figures represent scenario-based technical estimates, not economically feasible or confirmed installation capacity.

### 6. Digital Infrastructure

Assessment of regional digital connectivity.

- Broadband availability
- Gigabit connectivity
- Fibre infrastructure availability
- 4G mobile coverage
- 5G mobile coverage
- 5G standalone coverage

---

## Interactive 3D Digital Twin

The digital twin extends the analytical platform with an interactive three-dimensional representation of the region.

### Building Geometry

Official Level of Detail 2 (LoD2) building models provide detailed building and roof geometries across all 12 municipalities.

The data-processing workflow converts official CityGML geometries into spatially tiled assets for browser-based visualization.

### Terrain

Official 1 m digital terrain model data from Hessen is integrated into the rendering terrain, supplemented by open elevation data where official coverage is unavailable.

### Vegetation

Tree candidates are extracted from digital surface and terrain models.

The vegetation workflow includes:

- Height-above-ground calculation
- Building footprint masking
- Vegetation candidate detection
- Tree crown identification
- Estimated tree height and crown dimensions
- Integration into the interactive 3D environment

Detected tree candidates are statistical and geometric estimates rather than a verified individual-tree inventory.

### Surface Appearance

Roof colours are estimated from aerial orthophotography and spatially matched to official roof geometries.

Ground vegetation is classified using aerial imagery and height information.

Building façades, windows and selected infrastructure details are procedurally represented and should not be interpreted as surveyed visual characteristics.

### Environmental Visualization

The digital twin includes integrated environmental overlays:

- Modelled land surface temperature
- Surface urban heat island intensity
- Flood hazard scenarios

These layers allow users to connect environmental patterns with the physical structure of the built environment.

---

## Technical Architecture

The project follows a multi-stage geospatial data-processing and visualization architecture.

    Open Geospatial Data
             |
             v
    Data Acquisition & Validation
             |
             v
    Spatial Processing & Integration
             |
             v
    Statistical Analysis & Machine Learning
             |
             +----------------------------+
             |                            |
             v                            v
    Integrated Spatial Database    3D Geometry Processing
             |                            |
             v                            v
    Dashboard & Map Explorer       Spatially Tiled 3D Assets
             |                            |
             +----------------------------+
                          |
                          v
                  Interactive Web Platform

The analytical pipeline and the web visualization platform are separated, allowing processed datasets and visualization assets to be updated independently.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python, TypeScript, JavaScript |
| Spatial analysis | GeoPandas, Shapely, Rasterio, PyProj |
| Numerical analysis | NumPy, Pandas, SciPy |
| Machine learning | Scikit-learn |
| Spatial visualization | QGIS, MapLibre GL |
| 3D visualization | Three.js, adapted Living Boston engine |
| 3D prototyping | Blender |
| Frontend | React, Vite |
| Data formats | GeoPackage, GeoTIFF, GeoJSON, CityGML, CSV |
| Version control | Git, GitHub |
| Deployment | Vercel |

---

## Data Sources

The project integrates publicly available datasets from multiple governmental, scientific and open-data initiatives.

Major sources include:

- Hessen's official surveying and geoinformation services
- German Census 2022
- Federal Agency for Cartography and Geodesy (BKG)
- OpenStreetMap
- Geofabrik
- Overture Maps Foundation
- Copernicus Land Monitoring Service
- Sentinel satellite imagery
- German Aerospace Center (DLR)
- European Environment Agency (EEA)
- German Federal Railway Authority (EBA)
- Hessen State Agency for Nature Conservation, Environment and Geology (HLNUG)
- Federal Network Agency
- Gigabit-Grundbuch
- Marktstammdatenregister
- European Commission Joint Research Centre / PVGIS

Data availability, reference years, spatial resolution and usage conditions vary across datasets.

Data sources retain their respective licenses and attribution requirements.

Detailed source documentation and methodology are being prepared for this portfolio repository.

---

## Potential Applications

The platform demonstrates potential applications of integrated spatial analytics and digital twin technology in:

- Urban and regional planning
- Climate adaptation strategies
- Infrastructure investment prioritisation
- Public service accessibility
- Renewable energy planning
- Environmental risk assessment
- Digital infrastructure development
- Municipal benchmarking
- Smart city strategies

The platform is designed as an exploratory decision-support prototype rather than an operational municipal planning system.

---

## My Contribution

My work on this project includes:

- Acquisition and integration of heterogeneous geospatial datasets
- Development of Python-based spatial processing workflows
- Geographic data quality assessment and validation
- Network-based accessibility modelling
- Statistical analysis and machine-learning model development
- Spatial cross-validation and temperature downscaling
- Processing and integration of official 3D building geometries
- Terrain and vegetation integration
- Orthophotography-based roof colour estimation
- Development of environmental visualization layers
- Dashboard and map explorer implementation
- Integration and deployment of the interactive web platform

The project was developed with AI-assisted programming and research.

The underlying 3D rendering engine is adapted from an existing open-source project, as acknowledged below.

---

## Open-Source Acknowledgements

The interactive 3D visualization builds upon the open-source [Living Boston](https://github.com/RealMithrandir/living-boston) project, distributed under the MIT license.

Living Boston provides the foundation for the browser-based 3D rendering and spatial tile architecture.

This independent project adapts and extends that foundation for the Main-Taunus district through the integration of official German building geometries, terrain models, vegetation detection, orthophotography-derived colours and geospatial analytical overlays.

The original software license and copyright notices are retained for the adapted engine.

Special acknowledgement goes to the original contributors and the open-source geospatial community.

OpenStreetMap data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

Third-party datasets and software remain subject to their respective licenses.

---

## Repository Scope

This repository is a public technical portfolio presenting the project's architecture, methodology, analytical results and selected implementation examples.

It is not the complete production source repository or a distribution of all underlying datasets.

The full development environment, raw geospatial data, generated deployment assets and private configuration are maintained separately.

---

## About

**Alexander Bracklo**

MSc in Economics for Smart Cities and Climate Policy  
École Polytechnique

Areas of interest:

- Smart Cities and Digital Twins
- Geographic Information Systems
- Spatial Data Science
- Infrastructure and Urban Development
- Machine Learning
- Climate Policy
- Digital Transformation

---

## Disclaimer

This is an independent personal project.

It is not affiliated with or endorsed by the Main-Taunus district, its municipalities, Living Boston or any data provider.

The platform is intended for research, demonstration and exploratory analysis. It is not designed for navigation, emergency response, engineering certification or legally binding planning decisions.

---

## Technical Documentation

- [System Architecture](docs/ARCHITECTURE.md)
- [Version 1.0 Methodology](docs/METHODOLOGY.md)
- [Version 2.0 Digital Twin Methodology](docs/METHODOLOGY_V2.md)
- [Version 1.0 Data Sources](docs/DATA_SOURCES_V1.md)
- [Data Attribution and Licensing](docs/ATTRIBUTION.md)

