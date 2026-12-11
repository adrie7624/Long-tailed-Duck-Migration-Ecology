# Long-tailed Duck Migration Ecology

# Overview
This project uses satellite telemetry data to investigate migration ecology of Long-tailed Ducks across the Bering, Chukchi, and Beaufort Sea regions. GIS analyses were used to identify migration corridors, delineate staging areas, evaluate marine habitat use, and examine movements among U.S., Russian, and international waters.

An ArcPy automation workflow was developed to reproduce the analysis from data preparation through final summary statistics and connectivity analyses.

# Research Questions
1. Main Question
    - What migration corridors and staging areas are used by Long-tailed Ducks across the Bering, Chukchi, and Beaufort Seas?
2. Supporting Questions
     - Where are the highest-use staging areas during migration?
     - How do habitat-use patterns vary with water depth and distance from shore?
     - How do Long-tailed Ducks connect marine ecosystems across Alaska, Russia, and the Bering Sea?
  
# Data Sources
1. Telemetry Data: longTailedDuck_USGS_ASC_argos
   
   Petersen, M.R., Flint, P.L., Grand, J.B., Mulcahy, D.M., Douglas, D.C., 2022, Tracking data for Lont-tailed Ducks (Clangula hyemalis) (ver 1.0, April 2022): U.S. Geological Survey data release, doi:10.5066/P95B6K20

2. Natural Earth Coastline
3. GEBCO Bathymetry
4. Marine Regions EEZ Boundaries (World EEZ v12)

# Methods
1. Data Preparation
   - Projected telemetry locations, EEZ boundaries, and bathymetry datasets to an Arctic equal-area coordinate system.
   - Generated migration tracks from individual telemetry observations.
2. Migration Corridor Analysis
   - Point To Line
   - Line Density
   - Natural Breaks Corridor Classification
3. Staging Area Analysis
   - Kernel Density Estimation (KDE)
   - Natural Breaks Classification of Core Staging Areas
4. Marine Habitat Analysis
   - Distance-to-shore calculations using the Near tool
   - Bathymetry extraction using Extract Multi Values To Points
   - Summary statistics for offshore distance and water depth
5. International Connectivity Analysis
   - Spatial Join with EEZ boundaries
   - Summaries of telemetry observations by sovereign waters
  
# Key Outputs
  - Migration Tracks
  - Migration Corridor Density
  - Core Migration Corridors
  - Kernel Density Surface
  - Core Staging Areas
  - Distance-to-Shore Statistics
  - Water Depth Statistics
  - EEZ Connectivity Analysis

# Resulting Maps
1. Study Area & Telemetry Locations
<img width="3300" height="2550" alt="Long-Tailed Duck Telemetry Locations" src="https://github.com/user-attachments/assets/e44a7964-ebd0-4ad1-999f-2cf8ccd114a8" />

2. Migration Corridor Use
<img width="3300" height="2550" alt="Migration Corridor Use" src="https://github.com/user-attachments/assets/2d22bbd2-fd0f-4e17-8c6e-8e9bdcb20e16" />

3. Core Staging Areas
<img width="3300" height="2550" alt="Staging Areas" src="https://github.com/user-attachments/assets/6ff17641-af4a-491a-9e45-e393aed8e3b3" />

# Summary Table Results

Bathymetry and distance-to-shore values were extracted for all 28,005 telemetry locations and summarized using descriptive statistics. The tables below report the resulting depth, distance-to-shore, and EEZ summary metric generated from the analysis workflow.




Water Depth Use

Bathymetry values were extracted from the GEBCO dataset and summarized across all telemetry locations.

Depth Statistics (m)

Mean = -0.230745

Median = -2

Minimum = -3593

Maximum = 936




Distance to Shore

Distance-to-shore values were calculated using the Near tool and summarized across all telemetry locations.

Distance Statistics (m)

Mean = 8216.09317

Median = 2937.465366

Minimum = 0.100107

Maximum = 388137.018592




EEZ Point Summary Statistics (Sovereign Frequency)

Canada = 142

Japan = 250

Russia = 6239

United States = 11,714

Null = 9,660

# Automation
The ArcPy workflow automates:
  - Projection of input datasets
  - Migration track generation
  - Corridor density analysis
  - Corridor classification
  - Kernel density analysis
  - Staging area classification
  - Distance-to-shore calculations
  - Bathymetry extraction
  - Habitat summary statistics
  - EEZ connectivity analysis
  - EEZ summary statistics

# Author
Adrie Hippard

M.S. Geography & Environmental Sustainability (Geospatial Technologies)

University of Oklahoma
   
