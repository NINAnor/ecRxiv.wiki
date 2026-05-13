# Welcome to the ecRxiv wiki!
Here you can find some information about naming convention and the recomended terminology that is used on ecRxiv.

# Naming convention
All indicators are given a unique code:

`CO_NAME_XXX`

where

`CO` = two letter country code (ISO 3166-1 alpha-2) indicator the country that the indicator applies to, or if it applies to multiple countries, the country of the main affiliation for the main author.

`NAME`= four letter code for the indicator group. Some indicators are unique, one of a kind. Others are clearly related. There are no definite rules for when two indicators beloing tot the same group, and there are no risk involved with treating two indicators are being in differetn groups when perhaps they shuold eb grouped. The indicator group is there only to ease the readability of the IDs and to group related indicators when sorting indicator list alphabetically. As a general rule, indicator groups are indicators developed by the same person or same group of indicator developers, and that relate to the same ecosystem characteristic. They may use different data, different methods, and concern different ecosystems, but they are in prinsiple trying to describe a similar aspect of the ecosystems. The letters are usually the first four letters of the full name, e.g. ALIE for indicators relating to alien species.

`XXX` = three digit number to distinguis indicators within the same group. If you are updating an existing indicator, i.e. creating an update that will replace the use of the existing version, then this should not affect the indicator ID, and it should not affect this number. Instead, different `XXX` can refer to alternative methodology for an indicator. If the same indicator is used more-or-less in the same way for two ecosystem types, `XXX` can also refer to ecosystem type.

# Versioning

Each indicator (each unique indicator ID) will also have its own version number with a form of MAJOR.MINOR.PATCH, or `x.y.z`, following the [Semantic Versioning system](https://semver.org/). 

- z is for changes that don't affect the numbers (indicator values).
- y is for changes that include new data, like an update.
- x is for when new concepts are introduced, like new reference levels etc.

Version 0.1.0 denotes a draft or beta version, not ready for wide use. Version 1.0.0. is used for the first operational version. The version number is not part of the indicator ID. Each version update (whether major, minor or patch updates) get their own persistent URL and citation.

# Recomended terminology

|Term|Definition|
|---|----|
|Indicator|Short for ecocystem condition indicator. Defined as in SEEA EA as a normalised variable.|
|Variable|Short for ecosystem condition variable. Some quantitative data that describes a ecosystem characteristic. The variable can use any units (e.g. biophysical units).|
|Metric|A variable OR an indicator.|
|Ecosystem characteristic|Referes to some aspect of ecosystems that are included in the definition of the refernce condition (i.e. a citerion for describing good ecosystem condition).|
|Ecosystem condition|Defined as in SEEA EA: Ecosystem condition is the quality of an ecosystem measured in terms of its abiotic and biotic characteristics|
|Reference condition|As in SEEA EA:  A reference condition is the condition against which past, present and future ecosystem condition is compared in order to measure relative change over time.|
|Reference levels|Variable values with corresponding indicator values. A special denotation of the type X<sub>*n*</sub> is used, where *n* goes from 0 to 100 and refers to the corresponding indicator value (in percentage). E.g. X<sub>0</sub> is the lower and X<sub>100</sub> is the upper reference level. There can be any number of reference levels for each variable.|
|Threshold value|Referes to X<sup>60</sup>, denoting the class boarder between good and bad condition.|
|Scaling|Refers to a modification of variables where X<sub>0</sub> is mapped to 0 and X<sub>100</sub> is mapped to 1 on the indicator scale.|
|Truncating|Refers to mapping all variable values below X<sub>0</sub> to 0 and all variable values above X<sub>100</sub> to 1 on the indicator scale|
|Transforming|Refers to any modificatio of the default linear relationship between X<sub>0</sub> and X<sub>100</sub>, such as piecewise linear transformation using additional reference levels.|
|Normalisation|Referes to the process for converting variables to indicators using one or severeal of scaling, truncattion, and transformation|

# Open Science badges
Individual indicator documentations are rewarded badges reflecting their conformity to open science practices. 
Two pillars of good practice are currently recognized here: data availability and code reproducibility.
Finally, an overall open science badge shows the minimum badge or quality across these pillars.

## Data availability

- **GOLD** - *Data Integrated*: data published alongside the indicator, or programmatically integrated in the workflow with a direct, unambiguous link with no barriers to access. Although not a requirement, data should ideally be FAIR, published in a trusted repository with a persistent identifier (e.g., DOI), in open, non-proprietary formats, and with rich metadata.

- **SILVER** - *Data available via manual download*: includes a reference to a public repository where the data is openly published with a persistent identifier.

- **BRONSE** - *Data available upon request*: data can be made available upon request, but may be in proprietary or aggregated format, and without unambiguous versioning. 
 
- **NONE** - *Data restricted or not available*: data not available, under a restrictive license, or available only after payment.

## Code reproducibility
To decide the code reproducibility one should assume the data availability is gold standard. Otherwise the code would not be executable.

- **GOLD** - *Fully reproducible environment*: The code is run in a fully reproducible environment (e.g. using  Docker, Nix, Renv) and all calculations are scripted and executable within the `.qmd` file.

- **SILVER** - *Documented and executable*: All data handling and calculations are scripted and included in the `.qmd` file. Dependencies are clearly listed (e.g. by printing `sessionInfo()` in an R session).

- **BRONZE** - *Partial code*: At least parts of the data handling or calculations are documented elsewhere (and is references to), or the code that is provided is not sufficient for reproduction.

- **NONE** - *Code not available*: The documentation is limited to metadata, textual description and/or results.

# Status badge
Indicator fact sheets are decorated with a badge indicating the operational status of indicator:

- Operational - documentation is complete, and indicator values can be calculated as described below
- Under development - the documentation and/or the methods are incomplete and needs further development before reliable indicator values can be calculated
- Deprecated - describing an indicator that is deprecated and not targeted for further development

# License

All submissions are automaticlly assigned the GNU GPL v3 license. If you want to use a different license, please contact ecRxiv admin to get help. It is possible, but we just need to create a the correct badge for the license you want to have, and to include it in the html output.

# Ecosystem Condition Typology (SEEA ECT)

based on [Czúcz et al., 2021](https://oneecosystem.pensoft.net/article/58218/)

**Abiotic ecosystem characteristics** |  
-- | --
  | Class *A1. Physical state characteristics*: physical descriptors of the abiotic components of the ecosystem(e.g. soil structure, water availability)
  | Class *A2. Chemical state characteristics*: chemical composition of abiotic ecosystem compartments (e.g. soil nutrient levels, water quality, air pollutant concentrations)
**Biotic ecosystem characteristics** |  
  | Class *B1. Compositional state characteristics*: composition / diversity of ecological communities at a given location and time (e.g. presence / abundance of key species, diversity of relevant species groups) | EEC, EI (EBV)
  | Class *B2. Structural state characteristics*: aggregate properties (e.g. mass, density) of the whole ecosystem or its main biotic components (e.g. total biomass, canopy coverage, chlorophyll content, annual maximum NDVI) | EI, EBV (EEC)
  | Class *B3. Functional state characteristics*: summary statistics (e.g. frequency, intensity) of the biological, chemical and physical interactions between the main ecosystem compartments (e.g. primary productivity, community age, disturbance frequency) | (EEC, EI, EBV)
**Landscape level characteristics** |  
  | *Class C1. Landscape and seascape characteristics*: metrics describing mosaics of ecosystem types at coarse (landscape, seascape) spatial scales (e.g. landscape diversity, connectivity, fragmentation)


# Ecosystem typology

In the top YAML of template.qmd you are asked to add information about _Realm_, _Biome_, and _Ecosystem_. We follow the [GET](https://global-ecosystems.org/). Please use the following standardized names:

**REALMS**

* Terrestrial (T)
* Freshwater (F)
* Marine (M)
* Subterranean (S)
* Subterranean-Freshwater (SF)
* Subterranean-Marine (SM)
* Freshwater-Terrestrial (TF)
* Marine-Terrestrial (MT)
* Marine-Freshwater-Terrestrial (MFT)

**BIOME**

* T1 Tropical-subtropical forests biome
* T2 Temperate-boreal forests and woodlands biome
* T3 Shrublands and shrubby woodlands biome
* T4 Savannas and grasslands biome
* T5 Deserts and semi-deserts biome
* T6 Polar-alpine (cryogenic) biome
* T7 Intensive land-use biome
* S1 Subterranean lithic biome
* S2 Anthropogenic subterranean voids biome
* SF1 Subterranean freshwaters biome
* SF2 Anthropogenic subterranean freshwaters biome
* SM1 Subterranean tidal biome
* TF1 Palustrine wetlands biome
* F1 Rivers and streams biome
* F2 Lakes biome
* F3 Artificial wetlands biome
* FM1 Semi-confined transitional waters biome
* M1 Marine shelf biome
* M2 Pelagic ocean waters biome
* M3 Deep sea floors biome
* M4 Anthropogenic marine biome
* MT1 Shorelines biome
* MT2 Supralittoral coastal biome
* MT3 Anthropogenic shorelines biome
* MFT1 Brackish tidal biome

**ECOSYSTEM**

* T1.3 Trop montane rainforests
* T1.4 Trop heath forests
* T1.2 Trop dry forests
* T1.1 Trop lowland rainforests
* T2.1 Boreal/montane forests
* T2.2 Deciduous temperate forests
* T2.3 Oceanic temp rainforests
* T2.4 Warm temp rainforests
* T2.5 Temp pyric humid forests
* T2.6 Temp sclerophyll forests
* T3.1 Seas dry trop shrublands
* T3.4 Rocky pavements
* T3.2 Seas dry temp shrublands
* T3.3 Cool temp heathlands
* T4.4 Temp woodlands
* T4.1 Trophic savannas
* T4.2 Pyric tussock savannas
* T4.3 Hummock savannas
* T4.5 Temperate grasslands
* T5.3 Sclerophyll hot deserts
* T5.5 Hyper-arid deserts
* T5.4 Cool temperate deserts
* T5.2 Succulent/Thorny deserts
* T5.1 Semi-desert steppe
* T6.5 Trop alpine grassland
* T6.1 Permanent snow
* T6.2 Polar/alpine rock
* T6.3 Polar tundra
* T6.4 Temp alpine grasslands
* T7.4 Urban and industrial
* T7.1 Croplands
* T7.2 Sown pastures and fields
* T7.3 Plantations
* T7.5 Semi-natural old fields
* TF1.2 Temp forested wetlands
* TF1.1 Trop flooded/peat forests
* TF1.3 Permanent marshes
* TF1.4 Seasonal floodplain marshes
* TF1.5 Episodic arid floodplains
* TF1.6 Boreal/temperate bogs
* TF1.7 Boreal/temperate fens
* F1.5 Season lowland rivers
* F1.4 Season upland strems
* F1.3 Freeze-thaw streams
* F1.2 Perm lowland rivers
* F1.1 Perm upland streams
* F1.7 Large rivers
* F1.6 Episodic arid rivers
* F2.10 Subglacial lakes
* F2.1 Large perm lakes
* F2.2 Small perm lakes
* F2.3 Seasonal lakes
* F2.4 Freeze-thaw lakes
* F2.5 Ephemeral lakes
* F2.6 Perm salt lakes
* F2.8 Artesian springs/oases
* F2.9 Geothermal wetlands
* F2.7 Ephem salt lakes
* F3.2 Constructed lacustrine wetlands
* F3.3 Rice paddies
* F3.4 Freshwater aquafarms
* F3.5 Canals and drains
* F3.1 Large reservoirs
* FM1.2 Riverine estuaries and bays
* FM1.1 Deepwater coastal inlets
* FM1.3 Closed/open inlets
* M1.5 Marine animal forests
* M1.9 Upwelling zones
* M1.8 Subtidal mud plains
* M1.7 Subtidal sand beds
* M1.6 Subtidal rock reefs
* M1.4 Shellfish beds and reefs
* M1.3 Photic coral reefs
* M1.2 Kelp forests
* M1.1 Seagrass meadows
* M1.10 Rhodolith beds
* M2.2 Mesopelagic ocean waters
* M2.5 Sea ice
* M2.3 Bathypelagic ocean waters
* M2.1 Epipelagic waters
* M2.4 Abyssopelagic ocean waters
* M3.4 Seamounts
* M3.7 Chemosynthetic
* M3.6 Hadal
* M3.1 Continental slopes
* M3.5 Deepwater biogenic beds
* M3.2 Submarine canyons
* M3.3 Abyssal plains
* M4.1 Submerged artificial structures
* M4.2 Marine aquafarms
* MFT1.3 Coastal saltmarsh
* MFT1.1 River deltas
* MFT1.2 Intertidal forests
* MT1.1 Rocky shores
* MT1.3 Sandy shores
* MT1.2 Muddy shores
* MT1.4 Cobble shores
* MT2.2 Seabird rookeries
* MT2.1 Coastal shrublands and grasslands
* MT3.1 Artificial shores
* S1.1 Aerobic caves
* S1.2 Endolithic systems
* S2.1 Anthropogenic subterranean voids
* SF1.1 Underground streams and pools
* SF1.2 Groundwater ecosystems
* SF2.2 Flooded mines
* SF2.1 Water pipes and canals
* SM1.2 Anchialine pools
* SM1.1 Anchialine caves
* SM1.3 Sea caves

