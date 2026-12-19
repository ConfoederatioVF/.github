# Velkscala 1.0

Last updated: **19 December 2026**

A consistent geospatial database of demographic, land use, and ecological indicators from 10000BC-2026AD, at 5-arcmin resolution. Rasters are WGS84 Equirectangular, 4320×2160, and split into 219 timesteps: 100-year intervals from 10000BC to 1700AD, 10-year intervals from 1700AD to 1950AD, and 1-year intervals since. 1AD uses the year 0 for technical purposes.

Using an anchoring methodology with cropland, pasture, and urban population, each watershed’s cumulative population was then backcalculated using summed probability distributions. All watersheds are anchored to 1AD due to [ArchaeoGLOBE](https://doi.org/10.1126/science.aax1192) constraints.

Human settlement layers and concomitant research are contained separately in Stadestér and Viscount, please see **Associated Datasets**. Unlike raster datasets, it is primarily in `.json` form to model discrete city information. Since rasters are encoded as GeoPNG, `app.R` contains an R Shiny app able to decode GeoPNGs.

For those without access to R Studio, you may also use the live data portal at [Confoederatio Dataview](https://dataview.confoederatio.org/).

## Associated Datasets.

For socioeconomic researchers, the following open datasets may also prove valuable:

1. Stadestér (Cities, part of Velkscala) | [Datavault (All versions)](https://datavault.confoederatio.org/s/QcXSrmcA7qYSmR6)
2. Velkscala (Demographics) | [Datavault (1.0)](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b) | [Viscount (Internal Demographic Research)](https://datavault.confoederatio.org/s/KQGzFH3xmYpcAXC)
3. Eoscala (Economics) | [Datavault (1.5)](https://datavault.confoederatio.org/s/2Kytdej7ABpw4rr) - Subadministrative divisions used in certain demographic models may be found here, in `admin_modern/`.
4. Atlas (Polities) | [Datavault (1.0)](https://datavault.confoederatio.org/s/rPntqXwCxzXg4Bk)

### Data Structure.

**Cities.** Please see Stadestér for city and human settlement data.

**Demographics.**

- `age_sex/` - Age/sex cohort structures, aggregates.
  - The following age cohorts are available: 
    - `00`: 0-1 year olds.
    - `01`: 1-5 year olds.
    - `05` - `75`: 5-year age bands from 5 years of age to 75 years of age.
    - `80+`: Those aged 80 and older.
  - `f/m_<age>_<year>.png` - Contains total populations stratified by age and sex.
- `births/` - Total aggregate births.
- `deaths/` - Total aggregate deaths, stratified by sex.
  - `female_deaths_<year>.png` - Total female deaths modelled for this year.
  - `male_deaths_<year>.png` - Total male deaths modelled for this year.
- `migration/` - Net migration flows, stratified by sex.
  - `female_net_migration_<year>.png` - Total female net migration.
  - `male_net_migration_<year>.png` - Total male net migration.
  - `net_migration_<year>.png` - Lump-sum net migration, both sexes.
- `population_density/` - Population density by ihb/km².
- `population_rural/` - Total rural and periurban populations.
- `population_total/` - Total aggregate populations.
- `population_urban/` - Total urban populations.

  
**Land Use.**

- `landcover/` - Separate land cover models, part of [Hollinger](https://github.com/ConfoederatioVF/Hollinger). All landcover rasters are assessed at 5-arcmin. Vector data is also available for discrete classifications.
  - `anthromes.nc`: Replacement Anthromes12k classifications.
    - 0: Water
    - 11: Urban; 12: Mixed settlements
    - 21: Rice villages; 22: Irrigated villages, 23: Rainfed villages, 24: Pastoral villages
    - 31: Residential irrigated croplands, 32: Residential rainfed croplands, 33: Populated croplands, 34: Remote croplands
    - 41: Residential rangelands, 42: Populated rangelands, 43: Remote rangelands
    - 51: Residential woodlands, 52: Populated woodlands, 53: Remote woodlands, 54: Inhabited drylands
    - 61: Wild woodlands, 62: Wild drylands, 63: Ice
  - `holdridge_lifezones.nc`: Holdridge lifezones (Biomes).
    - 0: Water
    - 1: Polar desert
    - 2: Subpolar dry tundra, 3: Subpolar moist tundra, 4: Subpolar wet tundra, 5: Subpolar rain tundra
    - 6: Boreal desert, 7: Boreal dry scrub, 8: Boreal moist forest, 9: Boreal wet forest, 10: Boreal rain forest
    - 11: Cool temperate desert, 12: Cool temperate desert scrub, 13: Cool temperate steppe, 14: Cool temperate moist forest, 15: Cool temperate wet forest, 16: Cool temperate rain forest
    - 17: Warm temperate desert, 18: Warm temperate desert scrub, 19: Warm temperate thorn steppe, 20: Warm temperate dry forest, 21: Warm temperate moist forest, 22: Warm temperate wet forest, 23: Warm temperate rain forest
    - 24: Subtropical desert, 25: Subtropical desert scrub, 26: Subtropical thorn woodland, 27: Subtropical dry forest, 28: Subtropical moist forest, 29: Subtropical wet forest, 30: Subtropical rain forest
    - 31: Tropical desert, 32: Tropical desert scrub, 33: Tropical thorn woodland, 34: Tropical very dry forest, 35: Tropical dry forest, 36: Tropical moist forest, 37: Tropical wet forest, 38: Tropical rain forest
  - `koeppen_geiger.nc`: Köppen-Geiger (Climate).
    - 0: Water
    - 1: Af (Tropical, rainforest), 2: Am (Tropical, monsoon), 3: Aw (Tropical, savannah)
    - 4: BWh (Arid, desert, hot), 5: BWk (Arid, desert, cold), 6: BSh (Arid, steppe, hot), 7: BSk (Arid, steppe, cold)
    - 8: Csa (Temperate, dry summer, hot summer), 9: Csb (Temperate, dry summer, warm summer), 10: Csc (Temperate, dry summer, cold summer)
    - 11: Cwa (Temperate, dry winter, hot summer), 12: Cwb (Temperate, dry winter, warm summer), 13: Cwc (Temperate, dry winter, cold summer)
    - 14: Cfa (Temperate, no dry season, hot summer), 15: Cfb (Temperate, no dry season, warm summer), 16: Cfc (Temperate, no dry season, cold summer)
    - 17: Dsa (Cold, dry summer, hot summer), 18: Dsb (Cold, dry summer, warm summer), 19: Dsc (Cold, dry summer, cold summer), 20: Dsd (Cold, dry summer, very cold winter)
    - 21: Dwa (Cold, dry winter, hot summer), 22: Dwb (Cold, dry winter, warm summer), 23: Dwc (Cold, dry winter, cold summer), 24: Dwd (Cold, dry winter, very cold winter)
    - 25: Dfa (Cold, no dry season, hot summer), 26: Dfb (Cold, no dry season, warm summer), 27: Dfc (Cold, no dry season, cold summer), 28: Dfd (Cold, no dry season, very cold winter)
    - 29: ET (Polar, tundra), 30: EF (Polar, frost)
  - `landarea.nc`: Land/Glacier/Sea surface area (km²). Land is positive, glaciers are negative (abs. value), and sea is 0.
  - `trewartha.nc`: Trewartha (Climate).
    - 0: Water
    - 1: Ar (Tropical wet), 2: Am (Tropical monsoon), 3: Aw (Tropical wet-dry, dry winter), 4: As (Tropical wet-dry, dry summer)
    - 5: BWh (Subtropical/tropical desert), 6: BWk (Temperate/boreal desert), 7: BSh (Subtropical/tropical steppe), 8: BSk (Temperate/boreal steppe)
    - 9: Cs (Subtropical dry summer), 10: Cw (Subtropical dry winter), 11: Cr (Subtropical humid)
    - 12: Do (Temperate oceanic), 13: Dc (Temperate continental)
    - 14: Eo (Boreal oceanic), 15: Ec (Boreal continental)
    - 16: Ft (Polar tundra), 17: Fi (Polar ice cap)
  - `carrying_capacity/k_eff_<year>.png` - Estimated carrying capacity per gridcell, based on a coupled Miami-Montréal model with additive terms: [Ramankutty et al. (2002)](https://doi.org/10.1046/j.1466-822x.2002.00294.x) for agricultural capacity, [Binford (2001)](https://archive.org/details/constructingfram0000binf)-[Eriksson et al. (2012)](https://www.pnas.org/doi/10.1073/pnas.1209494109) for aquatic capacity, and [Tallavaara et al. 2018](https://www.pnas.org/doi/pdf/10.1073/pnas.1715638115) for hunter-gatherers.
  - `elevation/elevation_<year>.png` - Elevation in metres from contemporaneous sea level.
  - `evapotranspiration/`: 
    - The following time periods are available:
      - `01-12`: Months from January to December (mm/month).
      - `annual`: Combined values for the selected timestep (mm/year).
    - `aet/evapotranspiration_aet_<time>_<year>.png`:  Actual evapotranspiration.
    - `pet/evapotranspiration_pet_<time>_<year>.png`: Potential evapotranspiration
  - `landarea/land_surface_<year>.geojson.gz` - Vector files for changing coastlines and lakes, with a spatial precision of ±1km (30-arcsec).
  - `metadata/global_island_arrival_year.png` - Human settlement years and voyaging windows for islands and isolated landmasses (float32).
  - `precipitation/` - Rainfall for the selected time interval.
    - The following time periods are available:
      - `01-12`: Months from January to December (mm/month).
      - `annual`: Combined values for the selected timestep (mm/year).
    - `precipitation_<time>_<year>.png`
  - `temperature/` - Mean temperature in centigrade for the selected time interval.
    - The following time periods are available:
      - `01-12`: Months from January to December (average C for that month).
      - `annual`: Combined values for the selected timestep (average C for that year).
    - `temperature_<time>_<year>.png`
  - `water_availability/w_eff_<year>.png` - Infiltrated annual precipitation, multi-flow-direction routed river runoff, alluvial/valley groundwater, shallow/artesian watertables and oases, and irrigation form effective precipitation.   
      
    The effective mm/yr rate is used to calculate effective AET/PET, bounding gridcell values from 0-1. Palaeoriver considerations, including estuaries and watersheds are taken into consideration.
- `landuse/` - Landuse covariates, largely processed from Hollinger, with legacy compatibility for the [History Database of the Global Environment (HYDE)](https://hyde-portal.geo.uu.nl/).   
    
  HYDE suffixes are given as `<year>AD/BC.png`. [Hollinger](https://github.com/ConfoederatioVF/Hollinger/) differs in modelling changes in coastline as well as marginal coasts and island nations.
  - `alcc/` - Anthropogenic Land Cover Change, modelled from [KK10](https://journals.sagepub.com/doi/10.1177/0959683610386983) and [LUH2](https://luh.umd.edu/). Due to its input datasets, it is the only indicator to not model coastline changes.
  - `conv_rangeland`: Converted Rangeland (km^2/cell)
  - `cropland`: Cropland (km^2/cell)
  - `grazing`: Grazing Land (km^2/cell)
  - `ir_norice`: Irrigated Non-Rice Cropland (km^2/cell)
  - `ir_rice`: Irrigated Rice Cropland (km^2/cell)
  - `pasture`: Pasture Area (km^2/cell)
  - `rangeland`: Rangeland Area (km^2/cell)
  - `rf_norice`: Rainfed Non-Rice Cropland (km^2/cell)
  - `rf_rice`: Rice Cropland (km^2/cell)
  - `shifting`: Shifting Cultivation (km^2/cell)
  - `tot_irri`: Irrigated Area (km^2/cell)
  - `tot_rainfed`: Rainfed Non-Rice Cropland (km^2/cell)
  - `tot_rice`: Rice Cropland (km^2/cell) 
  - These population artefacts are for internal/developer use only in **Partial Substrata Modelling**. Please use top-level variables under **Demographics** for actual population work.
  - `popc_`: Total Population (pop/cell)
  - `popd_`: Population Density (pop/km^2)
  - `rurc_`: Rural Population (pop/cell)
  - `uopp_`: Built-Up Area (km^2/cell)
  - `urbc_`: Urban Population (pop/cell)
