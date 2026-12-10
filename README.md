# Detecting and Monitoring Uncontrolled Urban Development and Traffic Congestion Hotspots in Ibadan Metropolis

## Project Overview

This research applies Geographic Information Systems (GIS), Remote Sensing and spatial statistical techniques to detect and monitor uncontrolled urban development and traffic congestion hotspots in Ibadan Metropolis, Oyo State, Nigeria.

The study investigates the relationship between urban expansion, development-control compliance and traffic congestion, providing geospatial evidence to support sustainable urban planning and transportation management.

The analysis integrates multi-temporal satellite imagery, building footprint data, statutory planning setback standards and field-based traffic observations.

## Study Area

The research focuses on Ibadan Metropolis, southwestern Nigeria, covering five Local Government Areas:

- Ibadan North
- Ibadan North-East
- Ibadan North-West
- Ibadan South-East
- Ibadan South-West

**Geographical extent:** Approximately 7°23′N–7°25′N and 3°55′E–4°01′E.

## Research Objectives

The study aims to:

1. Examine Land Use/Land Cover (LULC) changes between 2005 and 2025.
2. Detect and map areas experiencing uncontrolled urban development.
3. Identify and map traffic congestion hotspots within Ibadan Metropolis.
4. Analyse the relationship between urban development patterns and traffic congestion hotspots.

## Data Sources

The research employed:

- Landsat satellite imagery.
- Sentinel-2 satellite imagery.
- Building footprint datasets.
- Road network and transportation data.
- River and stream datasets.
- Railway and power transmission line datasets.
- Field-based traffic observation data.
- Oyo State physical planning standards.

## Methodology

### 1. Land Use/Land Cover Classification

Multi-temporal Landsat and Sentinel-2 imagery for 2005, 2010, 2015, 2020 and 2025 was processed using Google Earth Engine.

A supervised Random Forest classification algorithm was applied to generate LULC maps and examine changes in urban development patterns.

Classification accuracy was evaluated using confusion matrices, Overall Accuracy and Kappa coefficients.

### 2. Development-Control Compliance Assessment

GIS-based spatial analysis was used to identify buildings encroaching on statutory planning setback corridors.

The assessment covered:

- Road setbacks.
- River and stream setbacks.
- Power transmission line setbacks.
- Railway setbacks.

Buffer analysis, overlay analysis and spatial intersection techniques were used to assess compliance and identify development encroachment.

### 3. Traffic Congestion Assessment

Traffic congestion was assessed through field observations at selected road corridors and junctions.

Observations covered three daily periods:

- Morning
- Afternoon
- Evening

Traffic observations were used to examine variations in congestion intensity across selected locations.

### 4. Spatial Hotspot Analysis

Kernel Density Estimation (KDE) was applied to identify spatial concentrations of:

- Development encroachment.
- Traffic congestion.

The analysis helped identify areas requiring priority attention for development control and transportation planning.

### 5. Statistical Analysis

Descriptive and inferential statistical techniques were employed to investigate the relationship between uncontrolled urban development and traffic congestion.

The methods included:

- Pearson Product-Moment Correlation.
- Spearman Rank Correlation.
- Ordinary Least Squares (OLS) Regression.
- Log-Linear Regression.

## Key Findings

### Land Use/Land Cover Change

Built-up land increased substantially between 2005 and 2025.

| Indicator | 2005 | 2025 |
|---|---:|---:|
| Built-up area | 6,575 ha | 8,247 ha |
| Built-up percentage | 51.27% | 64.24% |
| Vegetation percentage | 36.20% | 30.36% |

### Classification Accuracy

Classification accuracy ranged from 76.1% to 91.4%, with Kappa coefficients ranging from 0.665 to 0.882.

### Development-Control Compliance

- 90.18% of the built-up area complied with statutory planning setbacks.
- Road-setback encroachment accounted for 96.17 hectares, approximately 79% of the total encroached area.
- Major encroachment concentrations were identified around Onireke, Beere Road and the Sabo–Oja'ba–Dugbe axis.

### Traffic Congestion Patterns

Traffic congestion exhibited location-specific temporal patterns.

- Bodija Market/Ojurin recorded a statistically significant evening peak (p = 0.0027).
- Mokola Roundabout recorded a statistically significant evening peak (p < 0.0001).
- Idi-Ape Junction showed no statistically significant difference between morning and evening traffic volumes (p = 0.0844).

## Tools and Technologies

- Google Earth Engine
- Geographic Information Systems (GIS)
- Remote Sensing
- Landsat Satellite Imagery
- Sentinel-2
- Random Forest Classification
- Kernel Density Estimation
- Buffer and Overlay Analysis
- Spatial Intersection
- Pearson and Spearman Correlation
- Ordinary Least Squares Regression

## Project Outputs

The research generated geospatial and analytical outputs, including:

- Historical LULC maps (2005–2025).
- LULC change analysis.
- Building setback buffer maps.
- Development encroachment maps.
- Planning compliance maps.
- Development encroachment hotspot maps.
- Traffic congestion hotspot maps.
- Traffic pattern analysis.
- Statistical assessment of urban development and traffic congestion.

## Research Significance

The study demonstrates how GIS and Remote Sensing can support the monitoring of uncontrolled urban development and traffic congestion.

Its findings provide spatial information that can support development-control enforcement, transportation planning, infrastructure management and sustainable urban development in Ibadan Metropolis.

## Research Document

**Title:** Detecting and Monitoring Uncontrolled Urban Development and Traffic Congestion Hotspots in Ibadan Metropolis.

**Degree:** M.Sc. Geo-Information Science.

**Institution:** University of Ibadan.

**Department:** Geography.

**Date:** August 2025.

**Thesis Author:** Akinyooye, Solagbade Emmanuel.

## Repository Purpose

This repository serves as a geospatial research documentation and portfolio space for the methods, analytical workflows, maps and findings associated with the Ibadan urban development and traffic congestion study.

---

*Geospatial intelligence for evidence-based urban planning and sustainable development.*
