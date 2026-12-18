# Land-suitability-project

# Description: 

This project aims to build a land suitability analysis (LSA) tool that allows users to independently weigh planning criteria.

Research Questions:

    How can combining environmental, infrastructure, and economic data influence the identification of development potential? 
    Does allowing users to assign weights to planning criteria improve the site planning process?  
    How does comparing minimum facility size and contiguous developable area in the LSA change site selection?

# File Organization: 

The main folders include: clean_data, figures, raw_data, scripts, reports, and archive


# Requirements: 

This project requires R and data from NYC Open Data/NYC MapPLUTO. 

# Datasets:

All datasets used in this project are available from NYC Open Data and MYC MapPLUTO

    Primary Land Use Tax Lot Output - Map (MapPLUTO)
        This dataset was too large too upload to GITHUB. Therefore, the dataset was broken down into ~20 individual files to allow upload to GITHUB.
        https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-Map-MapPLUTO-/f888-ni5f/about_data
        
    Future Floodplain 2020s (Historical)
            https://data.cityofnewyork.us/Environment/Future-Floodplain-2020s/aqw3-vugz/about_data
            
    MapPLUTO - Water Included (shp)
            https://www.nyc.gov/content/planning/pages/resources/datasets/mappluto-pluto-change
            
    NYC Wetlands
            https://data.cityofnewyork.us/dataset/NYC-Wetlands/p48c-iqtu/about_data"

# Dataset Application:


The above datasets are being used to determine if land parcels in NYC are suitable for development/redevelopment.
Currently, the presence of wetlands and floodplains are the determining factors in the Suitability Analysis. 

The presence of wetlands or floodplains detracts one point each. If not present, the parcel gains a suitability point for each feature not present. 
It is recommended to download the datasets instead of using files listed in the raw_data folder due to file size limitations. 

# Necessary Packages/Scripts: 

library(sf)

library(ggplot2) #will be used for mapping

library(dplyr)

library(readr)


# Data Analysis Steps:
1. Download all data from NYC Open Data. The mapping files are too large to upload to GitHub.
2. Use the data cleaning script to split the primary land use tax lot output csv into individual files.
3. Use the MN output.
4. Run the 2.Floodplains_Mapping script to run the initial suitability analysis
