---
layout: page
title: Model Description and Structure
description: Learn about the structure, biogeochemical processes, vegetation representation, land-use dynamics, disturbances, environmental drivers, inputs, and outputs represented by GDSTEM.
banner: /assets/images/banners/model-banner.jpeg
banner_alt: Savannah
---

# Model Description and Structure

GDSTEM is a process-based terrestrial ecosystem model that simulates coupled **carbon, nitrogen, and water dynamics** within natural and managed terrestrial ecosystems. The model represents vegetation structure, land-use and land-management dynamics, disturbance, and ecosystem responses to environmental drivers including climate, atmospheric CO₂, nitrogen deposition, and tropospheric ozone.

<img src="assets/images/gdstem-schematic.png"
     alt="Detailed schematic of the GDSTEM model"
     class="clickable-image">

*Figure 1. Schematic of GDSTEM showing the major ecosystem pools, fluxes, processes, and environmental inputs of an undisturbed stand. DOC and DON: dissolved organic carbon and nitrogen. Disturbances are shown in Figure 3.*

---

## Carbon, nitrogen, and water cycling

### Carbon cycle

GDSTEM represents the uptake, allocation, storage, and loss of carbon through vegetation, dead organic matter, and soils.

Vegetation carbon is distributed among structural and storage pools:

- Leaves
- Seeds
- Sapwood
- Heartwood
- Fine roots
- Labile carbon

Dead organic matter is held in **coarse woody debris** (from sapwood and heartwood turnover) and **fine litter** (from leaf and seed litterfall), which decompose into **soil organic matter**. Disturbances add a **standing dead** wood pool (see [Disturbances](#disturbances)).

Major carbon fluxes include gross primary productivity (GPP), maintenance and growth respiration, net primary productivity (NPP), vegetation turnover, litterfall, decomposition of dead wood, litter, and soil organic matter, heterotrophic respiration, dissolved organic carbon losses, and carbon fluxes associated with disturbance, land-use change, and management.

The model tracks changes in vegetation, dead organic matter, and soil carbon stocks through time in response to environmental conditions, ecosystem development, and disturbance.

### Nitrogen cycle

GDSTEM represents an **open nitrogen cycle** based on developments introduced in TEM6.0. Nitrogen can enter, cycle through, and leave terrestrial ecosystems through multiple pathways.

Processes represented include:

- Atmospheric deposition of oxidized and reduced nitrogen
- Symbiotic and non-symbiotic biological nitrogen fixation
- Ammonium and nitrate fertilization
- Nitrogen uptake by vegetation
- Nitrogen resorption from senescing leaves
- Mineralization and immobilization
- Nitrification and denitrification
- Emissions of nitrous oxide (N₂O), nitric oxide (NO), and dinitrogen (N₂)
- Nitrate leaching
- Dissolved organic nitrogen production, mineralization, and leaching

Soil inorganic nitrogen is represented as **ammonium and nitrate in two soil layers**, the same layers as soil water:

- **Inputs:** deposition and fertilizer enter the upper layer. Reduced deposition and ammonium fertilizer add to ammonium; oxidized deposition and nitrate fertilizer add to nitrate. Mineralization of organic nitrogen supplies ammonium in both layers.
- **Uptake:** roots take up ammonium and nitrate from both layers.
- **Transport:** nitrate moves with water, draining from the upper to the lower layer and leaching out of the rooting zone. Ammonium stays in its layer.
- **Nitrification and denitrification:** nitrification converts ammonium to nitrate and denitrification converts nitrate to gases, at rates that depend on temperature and soil moisture in each layer. Nitrification releases N₂O, NO, and N₂; denitrification releases N₂O and N₂.

Nitrogen availability interacts with vegetation productivity and carbon cycling, allowing nutrient limitation to influence ecosystem responses to environmental change.

### Water cycle

GDSTEM represents the major terrestrial hydrological processes controlling water availability to vegetation and the transfer of water through ecosystems.

Precipitation falls as rain or snow, part of it is intercepted by the canopy, and snow accumulates in a snowpack until it melts. Soil water in the rooting zone is represented in **two layers**: rain, snowmelt, and irrigation enter the upper layer, which also supplies soil evaporation; roots take up water from both layers; water drains from the upper to the lower layer and percolates from the lower layer to groundwater, which feeds runoff.

Evapotranspiration is computed separately for the soil and the canopy (Shuttleworth–Wallace). Water availability influences vegetation productivity and biogeochemical cycling, providing a coupled representation of carbon, nitrogen, and water dynamics.

---

## How a stand works

Within each ecosystem cohort, GDSTEM links plant physiology, carbon and nitrogen allocation, and decomposition:

- **Photosynthesis** is set jointly by light, atmospheric CO₂, water, nitrogen, and ozone. Stomatal conductance follows the Medlyn optimal-conductance model, and ozone reduces both photosynthesis and nitrogen uptake.
- **Water stress** depends on both soil water and the plant's hydraulic conductance through its stems and roots, so plant structure shapes drought response.
- **Allocation** of new carbon and nitrogen among leaves, sapwood, and roots compares the marginal benefit and cost of each tissue, so growth goes where it pays most. Heartwood forms from sapwood, and seeds receive a share of new growth.
- **Labile reserves** of carbon and nitrogen buffer the plant through months when respiration and growth exceed uptake.
- **Turnover** of leaves, seeds, wood, and roots supplies fine litter, coarse woody debris, and soil organic matter, which **decompose** at rates that depend on temperature and soil moisture.
- **Nitrogen** cycles through an open nitrogen cycle with inputs, internal recycling, and losses. Ammonium and nitrate are tracked separately in two soil layers.

---

## What sets GDSTEM apart

Compared with common practice among dynamic global vegetation models, GDSTEM combines several distinctive features:

| | Common practice | GDSTEM |
|---|---|---|
| **Time step** | Half-hourly or daily | Monthly forcing with daily integration |
| **Allocation** | Fixed fractions or allometry | Marginal benefit versus cost |
| **Water stress** | Soil-moisture factor | Soil water and plant hydraulic conductance |
| **Ozone** | Rarely represented | Reduces photosynthesis and nitrogen uptake |
| **Land use** | Plant functional type tiles with little history | Cohorts with age and land-use history |
| **Managed land** | Crops and pasture | C3 annual, C3 nitrogen-fixing annual, C4 annual, C3 perennial, and C4 perennial crops; C3 and C4 pasture; rangeland; urban land with vegetation and turf |

Individual models share some of these features, but few combine them. GDSTEM reads monthly climate but integrates with adaptive steps of at most one day and treats day and night separately for photosynthesis and evapotranspiration, which keeps simulations fast.

---

## Vegetation representation

GDSTEM represents major differences in vegetation physiology, structure, and ecosystem functioning using **plant functional types (PFTs)**, which are built from 25 **community types**. Each community type has its own parameter set controlling processes including photosynthesis, respiration, carbon allocation, vegetation turnover, nitrogen cycling, and water use.

Most PFTs are a single community type. **Mixed PFTs** combine two or three community types, each covering a fixed fraction of the area. In the table, **Type** is the community type number, and **Makeup** gives the community types of a mixed PFT and their share of the area. PFT numbers are those used in the land-cover maps; some numbers are not used.

Wetlands, floodplains, marshes, and mangroves are **placeholders** for a planned wetland model. For now, they use the parameters of the closest community type, without wetland processes such as flooding or methane emissions.

<style>
.pft-table { font-size: 0.8em; }
.pft-table th, .pft-table td { padding: 4px 8px; }
.pft-table td:nth-child(4n) { white-space: nowrap; }
.pft-table th:nth-child(5), .pft-table td:nth-child(5) { border-left: 2px solid #999; }
</style>

| PFT | Name | Type | Makeup | PFT | Name | Type | Makeup |
|:---:|---|:---:|---|:---:|---|:---:|---|
| 1 | Ice | 1 |  | 27 | Xeric woodland | 14 |  |
| 2 | Alpine tundra and polar desert | 2 |  | 28 | Tropical broadleaf evergreen forest | 15 |  |
| 3 | Moist and wet tundra | 3 |  | 29 | Tropical broadleaf deciduous forest | 16 |  |
| 4 | Boreal needleleaf evergreen forest | 4 |  | 30 | Tropical savanna | Mixed | 10&nbsp;(50%), 16&nbsp;(50%) |
| 5 | Boreal needleleaf evergreen woodland | Mixed | 3&nbsp;(50%), 4&nbsp;(50%) | 31 | Wet savanna | Mixed | 10&nbsp;(50%), 15&nbsp;(50%) |
| 6 | Boreal needleleaf deciduous forest (larch) | 5 |  | 32 | Tropical forested wetland | 15 | Wetland placeholder |
| 7 | Boreal needleleaf deciduous woodland | Mixed | 3&nbsp;(50%), 5&nbsp;(50%) | 33 | Tropical non-forested wetland | 10 | Wetland placeholder |
| 8 | Boreal forested wetland | 4 | Wetland placeholder | 34 | Tropical forested floodplain | 16 | Wetland placeholder |
| 9 | Boreal non-forested wetland | 3 | Wetland placeholder | 35 | Tropical non-forested floodplain | 10 | Wetland placeholder |
| 10 | Temperate needleleaf evergreen forest | 6 |  | 36 | Mangrove | 15 | Wetland placeholder |
| 11 | Temperate broadleaf deciduous forest | 7 |  | 40 | Urban with boreal needleleaf evergreen trees | Mixed | 17&nbsp;(55%), 18&nbsp;(25%), 4&nbsp;(20%) |
| 12 | Mixed temperate forest | Mixed | 6&nbsp;(50%), 7&nbsp;(50%) | 41 | Urban with temperate needleleaf evergreen trees | Mixed | 17&nbsp;(55%), 18&nbsp;(25%), 6&nbsp;(20%) |
| 13 | Temperate broadleaf evergreen forest | 8 |  | 42 | Urban with temperate broadleaf deciduous trees | Mixed | 17&nbsp;(55%), 18&nbsp;(25%), 7&nbsp;(20%) |
| 14 | Temperate savanna | Mixed | 7&nbsp;(50%), 9&nbsp;(50%) | 43 | Urban with temperate broadleaf evergreen trees | Mixed | 17&nbsp;(55%), 18&nbsp;(25%), 8&nbsp;(20%) |
| 15 | Temperate forested wetland | 7 | Wetland placeholder | 44 | Urban with xeric woodland trees | Mixed | 17&nbsp;(55%), 18&nbsp;(25%), 14&nbsp;(20%) |
| 16 | Temperate non-forested wetland | 10 | Wetland placeholder | 45 | Urban with tropical broadleaf evergreen trees | Mixed | 17&nbsp;(55%), 18&nbsp;(25%), 15&nbsp;(20%) |
| 17 | Temperate forested floodplain | 7 | Wetland placeholder | 46 | Urban with tropical broadleaf deciduous trees | Mixed | 17&nbsp;(55%), 18&nbsp;(25%), 16&nbsp;(20%) |
| 18 | Temperate non-forested floodplain | 10 | Wetland placeholder | 47 | Impervious surface | 17 |  |
| 19 | Salt marsh | 10 | Wetland placeholder | 48 | Turf lawn | 18 |  |
| 20 | Tidal freshwater marsh | 10 | Wetland placeholder | 50 | C3 annual crop (wheat) | 19 |  |
| 21 | C3 grassland | 9 |  | 51 | C3 nitrogen-fixing annual crop (soybean) | 20 |  |
| 22 | C4 grassland | 10 |  | 52 | C4 annual crop (maize) | 21 |  |
| 23 | Mixed C3/C4 grassland | Mixed | 9&nbsp;(50%), 10&nbsp;(50%) | 53 | C3 perennial crop (fruit and nut trees) | 22 |  |
| 24 | Mediterranean shrubland | 11 |  | 54 | C4 perennial crop (switchgrass) | 23 |  |
| 25 | Xeric shrubland | 12 |  | 60 | C3 pasture | 24 |  |
| 26 | Desert | 13 |  | 61 | C4 pasture | 25 |  |
{: .pft-table}

**Rangeland** is not a type of its own: it is grazed natural vegetation, or C3 or C4 grassland where forest was cleared for grazing.

Vegetation carbon is explicitly separated among structural components, allowing changes in vegetation allocation and structure to be represented through time.

---

## Land use, cohorts, and ecosystem history

Land-use and land-cover change is represented using a **cohort-based framework**.

Land-use transitions create or modify vegetation cohorts that retain information about ecosystem type, age, and land-use history. Multiple cohorts with different ages and histories can therefore coexist within the same grid cell.

<img src="assets/images/gdstem-cohort-approach.png"
     alt="Example of the GDSTEM cohort-based land-use framework"
     width="75%"
     class="clickable-image">

*Figure 2. Example of how GDSTEM represents historical land-use change using vegetation cohorts.*

This framework allows GDSTEM to represent the ecological consequences of historical land-use transitions and disturbance through their effects on vegetation structure, carbon and nitrogen stocks, and ecosystem fluxes.

The current model represents transitions among:

- Primary vegetation
- Secondary vegetation
- C3 annual crop
- C3 nitrogen-fixing annual crop
- C4 annual crop
- C3 perennial crop
- C4 perennial crop
- Pasture
- Rangeland
- Urban land

Crops are further divided into irrigated and rainfed cohorts. Timber harvest can also create secondary vegetation cohorts and alter ecosystem carbon stocks and fluxes.

---

## Disturbances

Disturbances act on each ecosystem cohort, which carries its vegetation, soil, detritus, and stand age.

<img src="assets/images/gdstem-disturbances.png"
     alt="Schematic of disturbances in GDSTEM: land-use change, timber harvest, and fire"
     class="clickable-image">

*Figure 3. Disturbances in GDSTEM: land-use change, timber harvest, and fire, the fate of the removed or killed biomass, and recovery of the stand.*

- **Land-use change** moves area among natural, agricultural, and urban states, driven by agricultural expansion and conversion, urbanization, and abandonment.
- **Timber harvest and clearcut** remove aboveground biomass from forests.
- Both send the removed biomass to the atmosphere immediately, to **10-year and 100-year product pools** that decay over time, or to **slash** left on site, which enters the coarse woody debris and fine litter pools.
- **Fire** combusts live and dead fuels, emitting carbon and nitrogen to the atmosphere, and kills part of the vegetation that it does not combust. Fire is driven by fuel availability and soil moisture, weather (temperature, humidity, and wind), lightning, and human ignition and suppression, which depend on population density and gross domestic product (GDP).
- Slash and the aboveground vegetation killed by fire enter the **disturbance legacy pools** (standing dead, coarse woody debris, and fine litter), which decompose, release CO₂, and transfer carbon and nitrogen to soil organic matter.
- After a disturbance, the stand **recovers**: vegetation regrows and its structure, productivity, and carbon and nitrogen balance develop toward the post-disturbance ecosystem state.

### Fire module

GDSTEM now includes a **fire module** based on the process-based fire scheme of Li et al. (2012) and its implementation in the Community Land Model (CLM5), adapted to the cohorts and the carbon and nitrogen pools of GDSTEM. Each month, it computes for each cohort:

- **Burned area**, from the number of ignitions, the availability and dryness of fuels, and the spread of fires. Crop fires are treated separately and follow a gridded calendar of crop burning.
- **Combustion** of leaves, wood, standing dead, coarse woody debris, and fine litter, and the resulting carbon and nitrogen emissions.
- **Mortality** of vegetation that is not combusted. Killed stems become standing dead wood, which later falls to coarse woody debris.

The fire module is optional and is still being evaluated. It is switched off in the current standard global simulations.

---

## Land management

GDSTEM represents several forms of land management that modify ecosystem carbon, nitrogen, and water dynamics.

Management processes include:

- **Crop calendars:** annual crops are sown, grow, and are harvested following a gridded crop calendar (GGCMI phase 3), with sowing date and time to maturity varying by location. Winter crops remain dormant during cold months, and wheat is grown as winter or spring wheat depending on the location.
- **Irrigation:** irrigated and rainfed crops are separate cohorts. Irrigated crops receive water to meet the soil-water deficit, net of rain and snowmelt, during their growing season.
- **Nitrogen fertilization** of crops, pasture, and turf lawn
- **Crop harvest**
- **Grazing** of pasture and rangeland, which removes a fraction of plant production and returns part of it as manure
- **Turf mowing**

**Pasture** and **rangeland** are represented as distinct grazing systems. Pasture represents managed C3 or C4 grassland that can receive irrigation and fertilization and is grazed more intensively, whereas rangeland is grazed natural vegetation without these management inputs.

Each crop category is represented by one crop: wheat for C3 annual crops, soybean for C3 nitrogen-fixing annual crops, maize for C4 annual crops, fruit and nut trees for C3 perennial crops, and switchgrass for C4 perennial crops.

Urban land is represented as a mixture of vegetated and non-vegetated components, including native vegetation, turf lawn, and impervious surfaces.

---

## Environmental drivers

GDSTEM represents ecosystem responses to interacting environmental and anthropogenic drivers, including:

- Climate variability and change
- Atmospheric CO₂
- Nitrogen deposition
- Tropospheric ozone
- Land-use and land-cover change
- Irrigation
- Fertilization

These drivers influence ecosystem productivity, vegetation structure, nutrient cycling, hydrology, and terrestrial carbon storage.

---

## Spatial and temporal configuration

For global applications, GDSTEM normally operates at:

- **0.5° latitude/longitude spatial resolution**
- **Monthly forcing**, integrated with adaptive time steps of at most one day

Historical global simulations represent changes in environmental conditions and land use beginning in **1700**.

The underlying model can also be applied at finer spatial and temporal resolutions for regional and site-level applications.

---

## Model inputs and outputs

### Major inputs

GDSTEM uses spatially and temporally varying information describing environmental conditions and human activities. Major inputs include:

- Climate
- Atmospheric CO₂
- Nitrogen deposition (oxidized and reduced)
- Tropospheric ozone
- Soil properties
- Vegetation and community-type distributions
- Land-use transitions
- Crop calendars
- Irrigation
- Nitrogen fertilization (ammonium and nitrate)
- Lightning, population density, GDP, and crop fire timing (fire module)
- Ecosystem-specific model parameters

### Major outputs

GDSTEM produces a broad range of ecosystem state variables and fluxes.

Major carbon-cycle outputs include:

- Gross Primary Productivity (GPP)
- Net Primary Productivity (NPP)
- Autotrophic respiration
- Heterotrophic respiration
- Net ecosystem carbon exchange
- Net Biome Productivity (NBP)
- Vegetation carbon
- Dead wood and litter carbon
- Soil carbon
- Crop harvest and product pools
- Burned area and fire emissions (fire module)

Nitrogen-cycle outputs include vegetation and soil nitrogen stocks, fluxes associated with nitrogen uptake, fixation, mineralization, nitrification, denitrification, and leaching, and emissions of N₂O, NO, and N₂.

Hydrological outputs include evapotranspiration and its components, soil moisture, drainage, and runoff.

The model also produces information describing vegetation structure, ecosystem cohorts, and land-use history.

---

## Net Biome Productivity

GDSTEM uses **Net Biome Productivity (NBP)** to represent the net terrestrial carbon balance after accounting for both ecosystem metabolism and additional carbon fluxes associated with disturbance, land-use change, product pools, dissolved organic carbon losses, and crop establishment.

NBP therefore provides a more complete measure of net ecosystem carbon exchange than the difference between NPP and heterotrophic respiration alone.

---

## Current model status

GDSTEM is under active **development, calibration, and evaluation**.

Current work includes calibration and benchmarking of the community types, continued improvement of ecosystem processes, and evaluation of the new **fire module**. Wetlands and permafrost are planned.

A comprehensive GDSTEM model description and evaluation manuscript is currently in preparation.

---

## Model code

The current GDSTEM source code is under active development. A public release of the current model version is planned as ongoing development, calibration, and evaluation progress.

---

## Documentation

Comprehensive model documentation is being developed alongside the GDSTEM description and evaluation manuscript and will be made available on this website.
