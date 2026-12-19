# Eoscala 1.5

Last updated: **16 December 2026**

A geospatial database of economic indicators and national accounts from 10000BC-2026AD, at 5-arcmin resolution. Most rasters are WGS84 Equirectangular, 4320×2160, and split into 219 timesteps: 100-year intervals from 10000BC to 1700AD, 10-year intervals from 1700AD to 1950AD, and 1-year intervals since. 1AD uses the year 0 for technical purposes. Cells with <1 inhabitant are excluded from per capita calculations.

Since rasters are encoded as GeoPNG, `app.R` contains an R Shiny app able to decode GeoPNGs. For those without access to R Studio, you may also use the web viewer at [Confoederatio Dataview](https://dataview.confoederatio.org/).

 The encoding of each set of rasters is given in **Data Structure**. All monetary units are given in Fiscal Year 2000 International Dollars (FY$2000). National Accounts are available starting from 1500AD, with global coverage from 1800AD onwards.

## Associated Datasets.

For socioeconomic researchers, the following open datasets may also prove valuable:

1. Stadestér (Cities, part of Velkscala) | [Datavault (All versions)](https://datavault.confoederatio.org/s/QcXSrmcA7qYSmR6)
2. Velkscala (Demographics) | [Datavault (1.0)](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b) | [Viscount (Internal Demographic Research)](https://datavault.confoederatio.org/s/KQGzFH3xmYpcAXC)
3. Eoscala (Economics) | [Datavault (1.5)](https://datavault.confoederatio.org/s/2Kytdej7ABpw4rr) 
4. Atlas (Polities) | [Datavault (1.0)](https://datavault.confoederatio.org/s/rPntqXwCxzXg4Bk)

⚠️ **Data Caveats.**

1. In certain cases we have chosen to preserve the statistical borders used by historians or statisticians in secondary/aggregate sources for academic purposes. Some borders may therefore be anachronistic.
2. `admin_modern/` undergoes post-processing to deal with coastline changes over the Holocene. Pixels not covered by the original raster are kNN-binned. Binned areas are snapped to palaeo-watersheds where available.

# File Structure.

Percentage data is normalised from 0-1.

- `admin_modern/` - Subadministrative divisions used in Eoscala 1.5/Velkscala 1.0 processing.
  - `geocodes.csv`: ISO3 geocodes table
  - `geocodes.png`: ISO3 raster
  - `hmd.png`: Special area codes used by the [Human Mortality Database (HMD)](https://www.mortality.org/).
  - `hmd_geocodes.csv`: HMD geocodes table
  - `iso2.png`: ISO2 raster used by the [World Inequality Database (WID)](https://wid.world/).
  - `iso2_geocodes.csv`: ISO2 geocodes table
  - `iso3_ilo_geocodes.csv`: ISO3 geocodes table used by [ILOSTAT](https://ilostat.ilo.org/).
- `GDP_nominal/` - GDP (Nominal), aggregate
- `GDP_nominal_pc/` - GDP (Nominal) per capita
- `GDP_PPP/` - GDP (PPP), aggregate
- `GDP_PPP_pc/` - GDP (PPP) per capita
- `gini/` - Economic inequality. This is a composite index of assessed wealth Gini (prior to 1800AD) and income Gini (after 1800AD), since wealth Gini after 1800AD is of limited utility due to changes in financial/legal structures.
- `labourforce/` - Economically active workforce, aggregate
  - `labourforce_f_<year>.png` - Female active labourforce
  - `labourforce_m_<year>.png` - Male active labourforce
  - `labourforce_t_<year>.png` - Total active labourforce
- `LFPR/` - Labourforce Participation Rate (LFPR). Determines share of working-age cohorts active in the workforce
  - `lfpr_f_<year>.png` - Female LFPR
  - `lfpr_m_<year>.png` - Male LFPR
- `national_accounts/` - Tabular modern national and subnational accounts from 1500-2026AD harmonised from [global-collaboratory](https://github.com/CAD-Preserves/global-collaboratory), [br-mitchell](https://github.com/CAD-Preserves/br-mitchell), and the World Inequality Database (WID). Source digitisations managed by [CAD-Preservés](https://github.com/CAD-Preserves).
  - `admin_rSNA/` - Contains areal masks utilised for processing national accounts.
    - `cities.geojson.gz`
    - `lod0.geojson.gz`
    - `lod1.geojson.gz`
    - `registry.json` - Contains mappings from global-collaboratory, br-mitchell, and WID onto GeoJSON masks by ID.
  - `config/` - Configuration files and human-readable names for national accounting indicators by dataset.
  - `subadmin_tables/` - Contains subadministrative and municipal accounts by source.
  - `tables/` - Harmonised tabular accounts, with the superset of br-mitchell, global-collaboratory, and WID representing target indicators.
    - See [br-mitchell README.md](https://github.com/CAD-Preserves/br-mitchell/blob/main/README.md) for human-readable indicator names (A-J).
    - Available stocks (A): A_AGE_SEX, A_CENSUS_POP, A_CITY_POP, A_INFANT_MORT, A_MIDYEAR_POP, A_MIGRATION, A_REGIONS_POP, A_VITAL_STATS
    - Available stocks (B): B_ACTIVE_POP, B_DISPUTES, B_UNEMPLOYMENT, B_WAGES_AGRI, B_WAGES_IND
    - Available stocks (C): C_AGRI_TRADE, C_BEVERAGES, C_COTTON_TOBACCO_RUBBER, C_CROP_AREA, C_CROP_OUTPUT, C_DAIRY, C_FISH, C_FRUIT, C_LIVESTOCK, C_MEAT_WOOL, C_OIL_CROPS, C_SUGAR, C_WINE, 
    - Available stocks (D): D_ALUMINIUM, D_BEER, D_CHEMICALS, D_COAL, D_COTTON_TEXTILES, D_CRUDE_STEEL, D_ELECTRICITY, D_ENERGY_ORE_TRADE, D_IND_INDEX, D_IRON_ORE, D_METALS_ORES, D_MINERALS, D_MOTOR_VEHICLES, D_NATURAL_GAS, D_PETROLEUM, D_PIG_IRON, D_TIMBER_PULP, D_WOOL_LINEN_SYNTH
    - Available stocks (E): E_COMMODITY_EXPORTS, E_TRADE_PARTNERS, E_TRADE_TOTALS
    - Available stocks (F): F_AVIATION, F_BROADCASTING, F_INLAND_WATERWAYS, F_MOTOR_VEHICLES, F_POSTAL_TELEGRAPH, F_RAIL_FREIGHT, F_RAIL_LENGTH, F_RAIL_PASSENGERS, F_SHIPPING, F_TELEPHONES 
    - Available stocks (G): G_BANKNOTES, G_COMMERCIAL_BANKS, G_GOV_EXPENDITURE, G_GOV_REVENUE, G_MONEY_SUPPLY, G_SAVINGS_BANKS
    - Available stocks (GC): GC_LABOUR_REL, GC_OCCUPATIONS
    - Available stocks (H): H_CONSUMER_PRICES, H_WHOLESALE_PRICES
    - Available stocks (I): I_SCHOOLS, I_UNIVERSITIES
    - Available stocks (J): J_BALANCE_OF_PAYMENTS, J_NATIONAL_ACCOUNTS, J_SECTOR_ORIGIN
    - Available stocks (WID): WID_CARBON, WID_DINA, WID_INSTITUTIONAL, WID_WEALTH
    - `catalog.json` - Structured metadata for all tables and indicators.
    - `<stock>.json` - Target indicator, formatted as follows:
      - `<stock>`: Object
        - `<areal_mask>`: Object
          - `<source_type>`: Array, where \[0\] is the year/date, \[1\] is the verbatim value, \[2\] is the harmonised value, and \[3\] is the unit.
    - `wid_regions/` - Fallback indicators for total regions from 1800-2026AD. Contains a subset of indicators previously listed.
- `professions/` - Share of employment by economic activity.
  - `percentage/` - Percentage data.  
    **Note.** Summing up percentages may result in figures >100% if including those `not_in_work`.
    - `agriculture_f/m/t_<year>.png` - % of Female/Male/Total Workforce in Agriculture
    - `manufacturing_f/m/t_<year>.png` - % of Female/Male/Total Workforce in Manufacturing
    - `services_f/m/t_<year>.png` - % of Female/Male/Total Workforce in Services.
    - `informal_labour_f/m/t_<year>.png` - % of Female/Male/Total Workforce in Informal Labour.
    - `not_in_work_f/m/t_<year>.png` - % of Female/Male/Total Workforce not in work.
  - `total/` - Aggregate workforce per economic activity.
    - `agriculture_f/m/t_<year>.png` - Total Female/Male/Total Workforce in Agriculture
    - `manufacturing_f/m/t_<year>.png` - Total Female/Male/Total Workforce in Manufacturing
    - `services_f/m/t_<year>.png` - Total Female/Male/Total Workforce in Services.
    - `informal_labour_f/m/t_<year>.png` - Total Female/Male/Total Workforce in Informal Labour.
    - `not_in_work_f/m/t_<year>.png` - Total Female/Male/Total Workforce not in work.
