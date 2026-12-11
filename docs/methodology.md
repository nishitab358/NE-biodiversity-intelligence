# Research Methodology

## 1. Introduction

The proposed project follows a phased, data-driven methodology to develop an AI-enabled biodiversity intelligence and discovery platform for North-East India.

The initial implementation will focus on a selected study area in Assam. The methodology combines biodiversity data acquisition, data quality assessment, geospatial analysis, machine learning, high-performance computing and interactive visualisation.

The workflow is designed to be modular and reproducible, allowing individual components to be developed, tested and evaluated independently.

## 2. Study Area Selection

The initial phase will identify a suitable pilot landscape in Assam.

Study-area selection will consider:

- Availability of biodiversity occurrence records.
- Geographic coverage and accessibility of datasets.
- Ecological diversity and research relevance.
- Availability of supporting geographic and environmental datasets.
- Feasibility of conducting spatial analysis within the project timeline.

The selected study area will serve as the initial testing environment before any wider regional expansion.

## 3. Biodiversity Data Acquisition

### 3.1 Primary Data Sources

The Global Biodiversity Information Facility (GBIF) will be investigated as a primary source of publicly accessible biodiversity occurrence records.

Additional sources may include:

- Public biodiversity repositories.
- Published scientific research datasets.
- Permitted institutional datasets.
- Relevant geographic and environmental data repositories.

### 3.2 Data Acquisition Process

The proposed acquisition workflow includes:

1. Identifying relevant datasets and their access conditions.
2. Defining geographic and taxonomic search criteria.
3. Retrieving available occurrence records.
4. Recording source information and dataset metadata.
5. Storing the original data separately from processed datasets.

### 3.3 Important Data Attributes

Potential attributes include:

- Scientific name.
- Taxonomic classification.
- Latitude and longitude.
- Observation date.
- Occurrence identifier.
- Basis of record.
- Dataset source.
- Coordinate uncertainty, where available.

The actual attributes will depend on the selected source and record availability.

## 4. Data Cleaning and Quality Assessment

Biodiversity occurrence datasets may contain duplicate records, missing attributes, invalid coordinates and inconsistent taxonomic information.

The data preparation stage will investigate:

### 4.1 Duplicate Detection

Identify duplicate or potentially repeated occurrence records using available identifiers and relevant combinations of attributes.

### 4.2 Coordinate Validation

Check for:

- Missing coordinates.
- Invalid latitude and longitude values.
- Records outside the selected study area.
- Potentially inaccurate or uncertain geographic positions.

### 4.3 Taxonomic Standardisation

Examine inconsistencies in scientific names and taxonomic classifications using suitable taxonomic reference services where available.

### 4.4 Missing-Value Assessment

Identify incomplete records and determine whether individual records should be retained, flagged or excluded from particular analyses.

### 4.5 Data Provenance

Preserve information about original data sources and processing operations to support traceability and reproducibility.

## 5. Geospatial Analysis

Geospatial analysis will be used to examine the distribution and documentation coverage of biodiversity records.

Proposed operations include:

- Mapping occurrence locations.
- Spatial aggregation of observations.
- Geographic distribution analysis.
- Analysis of record density.
- Comparison of geographic coverage across selected taxonomic groups.
- Integration with relevant land-cover, elevation and environmental datasets.

Proposed tools include Python, GeoPandas, Rasterio and QGIS.

The analysis will distinguish between the distribution of recorded observations and the actual distribution of species.

## 6. Biodiversity Knowledge-Gap Analysis

This phase will investigate areas and taxonomic groups with limited available biodiversity documentation.

Potential analytical dimensions include:

### 6.1 Geographic Coverage

Examine the spatial distribution of available records to identify areas with relatively limited documentation.

### 6.2 Temporal Coverage

Investigate how biodiversity records are distributed across observation periods.

### 6.3 Taxonomic Coverage

Examine the availability of records across selected taxonomic groups.

### 6.4 Interpretation

Areas with low record density will be treated as potential documentation gaps, not as evidence of species absence.

The analysis will also consider sampling bias, accessibility, data availability and geographic uncertainty.

