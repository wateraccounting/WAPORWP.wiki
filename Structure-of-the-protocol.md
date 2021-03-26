# Structure of the protocol 
The protocol has six modules, which are described in detail in the following sections. For each of the modules, a Jupyter notebook was developed, containing the scripts. Module 0 focuses on downloading WaPOR data on actual water consumption (ET), actual transpiration, reference evapotranspiration and net primary production. In Module 1, the pre-processing of the data to match the spatial resolution and remove non-crop pixels is conducted. In Module 2, the seasonal water consumption (transpiration, actual evapotranspiration, reference evapotranspiration and potential evapotranspiration) and seasonal net primary production are computed. In Module 3, different performance indicators are calculated. In Module 4, land and water productivity are computed. And finally in Module 5, bright spots and productivity gaps are calculated.  

![title](https://surfdrive.surf.nl/files/index.php/s/7rjr6C22BzDkDzR/download?path=%2F&files=Figmd_3a.png), ![title](https://surfdrive.surf.nl/files/index.php/s/7rjr6C22BzDkDzR/download?path=%2F&files=Figmd_3b.png) 

**Figure 1.** Flow chart for downloading WaPOR data and calculate performance indicators, land and water productivity and productivity gaps (Left) and a screenshot of the Jupyter notebook for the six modules (Right). 

## 1.	Download WaPOR data (Module 0)
**Notebook:** https://github.com/wateraccounting/WAPORWP/blob/master/Notebooks/Module_0_WaPOR_data_bulk_download.ipynb
##### Step 0a Import modules/libraries
##### Step 0b Read the geographical extent of the study area
##### Step 0c Bulk-download WaPOR data for the study area extent
The main objective of this module is to download the relevant data for the water productivity analysis protocol in the correct units. For these analyses, we need to download 6 different WaPOR layers (Table 1). The precipitation and reference evapotranspiration layer are available at 5 and 20 km resolution respectively. The other four layers, actual evapotranspiration and interception, transpiration, net primary production and land cover classification are all available at three different resolutions (250, 100 and 30 m). All layers, except land cover classification, are available at decadal, monthly and yearly temporal resolution. The land cover classification at 30 m is available at decadal and annual resolution; and at 250 and 100 m resolution it is available at annual resolution. For the analyses we are using the decadal data set, except land cover classification is annual data set. The WaPOR data is available for Africa and the Near East at 250 m resolution. The availability of the higher resolution data (100 and 30m) is dependent on your location (Table 2).

![title](https://surfdrive.surf.nl/files/index.php/s/7rjr6C22BzDkDzR/download?path=%2F&files=Table1_2.png)  

The scripts in this step first determine the geographical extent of the study area. By reading the shapefile of the area, it will use the outer extent to download the relevant data. The scripts for the bulk download correct the data for the conversion factor and correct for the units from an average daily value to the total amount in a decade by multiplying by the number of days in a decade. An example of the download script is provided in box 1. 

![title](https://surfdrive.surf.nl/files/index.php/s/7rjr6C22BzDkDzR/download?path=%2F&files=Box1.png) 

The script is pre-set at downloading decadal data from 1 January 2009 to 31 December 2019 and for level 2. These settings can be manually changed to fit your purpose. One can adjust the dates. If there is no level 2 data available at your site, or you have level 3 data available you can change the setting. There is also a facility to directly download monthly and yearly data, this can be done by changing the extension ‘decadal’ to ‘monthly’ or ‘yearly’. The script is pre-set to download WaPOR version 2, if there is another version available this can be easily changed. The settings which can be changed are highlighted red in box 1.



## 2.	Pre-processing WaPOR data (Module 1) 
**Notebook:** https://github.com/wateraccounting/WAPORWP/blob/master/Notebooks/Module_1_WaPOR_data_preparation.ipynb
##### Step 1a Import modules/libraries 
##### Step 1b Resample raster data 
##### Step 1c Filter non-cropped area using land cover map and project boundary 
![title](https://surfdrive.surf.nl/files/index.php/s/7rjr6C22BzDkDzR/download?path=%2F&files=Fig_M1.png) 
The main objective of this module is to prepare the data for analyses. Firstly, all data is sampled to the same resolution, even though many of the datasets are available at the same resolution, more coarse data such as reference evapotranspiration and precipitation need to be resampled. 
In the example case, we identified the area for analysis using a shapefile (project boundary) to crop out the area of investigation, this is followed by a procedure to mask out non-irrigated areas. Of course there are different ways to extract the area for analyses, which can be applied, but these are not elaborated upon in this protocol. 
For the analyses it is important to select a homogeneous area with one single crop type and similar crop season. 

## 3.	Computing Seasonal Water Consumption & Net Primary Production (Module 2) 
**Notebook:** https://github.com/wateraccounting/WAPORWP/blob/master/Notebooks/Module_2_SeasonalWaterConsumption%26NetPrimaryProduction.ipynb
##### Step 2a Set up: Import modules/libraries 
##### Step 2b Defining function and crop season
##### Step 2b Calculate seasonal T, ET, RET, ETp, NPP 
For agricultural purposes the seasonal values are important, these are calculated by summing the decadal amounts over a specified cropping season, defined by a start and end of crop season (SOS and EOS). The SOS and EOS are user-defined. Table 3 shows an example of such a crop season table which is used for the calculations. Table 3 is input data in excel format (df_SosEos.xlsx), which is read into Module 2 of the script.  Users could edit the dates (starting of season (SOS) and ending of season (EOS)).  The rows should end on the last month of the ending of season (EOS). ETp is calculated by multiplying crop coefficient (Kc) by reference evapotranspiration at monthly as well as seasonal time steps. Edit only the **Kc** values and the corresponding **Months** in the **df_Kc.xlsx** file in the data folder (Table 4), which is read into Module 2 of the script. The rows should end on the last month of the late-season stage.
![title](https://surfdrive.surf.nl/files/index.php/s/7rjr6C22BzDkDzR/download?path=%2F&files=Fig_M2.png)

## 4.	Calculate performance indicators (Module 3)
**Notebook:** https://github.com/wateraccounting/WAPORWP/blob/master/Notebooks/Module_3_CalculatePerformanceIndicators.ipynb
This module is used to calculate a number of performance indicators, namely uniformity, beneficial fraction, adequacy and relative water deficit.  
##### Step 3a Set up 
##### Step 3b Calculate Uniformity and Equity
Uniformity measures the evenness of the irrigation application in different parts of a field. This can be calculated by assessing the spatial uniformity of seasonal ET pixels that are within a field or plot of land.
Equity is the measure of equitable distribution of water to different users (i.e. farmers), which can be water users at a tertiary unit or among tertiary units under a particular secondary canal. Ideally, for equity, pixel values must be aggregated and averaged per field (or a block if comparisons are made between blocks), to arrive with an average seasonal ET per unit of area in each field. The coefficient variation of these values would then can be taken as an indication of equity in the scheme. In the absence of plot (or block) boundaries, the spatial uniformity of evapotranspiration per unit area (pixel) bases can be used to measure uniformity or equity. It is calculated as the coefficients of variation (CV) of seasonal ETa in the area of interest. A CV of 0 to 10 % is defined as good uniformity, CV of 10 to 25 % as fair uniformity and CV > 25 % as poor uniformity (Bastiaanssen et al., 1996; Molden and Gates, 1990; Karimi et al., 2019).


##### Step 3c Calculate Efficiency (Beneficial fraction)
Beneficial fraction (BF) is an indication of the efficiency of on-farm water and agronomic practices in converting water use to crop growth. It is the percentage of the water that is consumed as transpiration compared to overall field water consumption (ETa).  

##### Step 3d Calculate Adequacy
Adequacy (A) is the measure of the degree of agreement between available water and crop water requirements in an irrigation system (Bastiaanssen and Bos, 1999; Clemmens and Molden, 2007). It is calculated as the relative evapotranspiration, which is the ratio of actual evapotranspiration over potential evaporation (Equation 3) (Kharrou et al., 2013; Karimi et al., 2019). Potential evaporation is estimated as the product of average kc and RET.   

##### Step 3e Calculate Relative Water Deficit
Relative Water Deficit (RWD) provides an indication of the level of water shortage found in the irrigation system. It is calculated using the equation described in FAO 66 (Steduto et al., 2012) by applying for a mono-crop system, where the actual ET is compared to the maximum ET.

## 5.	Land and water productivity (Module 4)
**Notebook:** https://github.com/wateraccounting/WAPORWP/blob/master/Notebooks/Module_4_CalculateLand%26WaterProductivity.ipynb
##### Step 4a Set up 
##### Step 4b Calculate land productivity: i) biomass and ii) crop yield
**Land productivity** is is defined as the above-ground biomass production or yield in ton/ha/season, which are estimated from the seasonal net primary production using the following equations: 

![title](https://surfdrive.surf.nl/files/index.php/s/7rjr6C22BzDkDzR/download?path=%2F&files=Fig_M4a.png)

The parameters used in these equations are crop-specific and vary under different climatic conditions. There are several resource documents that can be consulted to obtain these parameters (Table 4). It is important to keep in mind that these parameters are based on literature and therefore stresses and management practices affecting the HI and mc cannot be incorporated. If there is local information, it is better to use that information.  
![title](https://surfdrive.surf.nl/files/index.php/s/7rjr6C22BzDkDzR/download?path=%2F&files=Fig_M4b.png)

##### Step 4c Calculate i) biomass water productivity and ii) crop water productivity
**Biomass and crop Water productivity** is estimated as the ratio of above-ground biomass or yield over actual evapotranspiration. 

## 6.	Productivity gaps and production projection (Module 5)
**Notebook:** https://github.com/wateraccounting/WAPORWP/blob/master/Notebooks/Module_5_BrightSpots%26ProductivityGaps.ipynb
##### Step 5a Set up 
##### Step 5b Calculate the target productivity
The **target productivity** is a target for land and water productivity which is attainable under the local climatic conditions. This step of the script describes how the target is set and how bright spots are identified and how the productivity gap (related to the target) is estimated.
The target can be set for individual years to incorporate specific wet or dry conditions during that particular year. In our case we set the default target at the 95 percentile of the land or water productivity for each year, this can be changed in the script. The corresponding ETa is also defined as the target ETa.
![title](https://surfdrive.surf.nl/files/index.php/s/7rjr6C22BzDkDzR/download?path=%2F&files=Fig_M5.png)

##### Step 5c Identify bright spots 
The **bright spots** are fields that have both land and water productivity equal to or greater than the targets. The location of the bright spots is then mapped for the individual targets (biomass or yield and water productivity as well as areas where both targets are exceeded. 
##### Step 5d Calculate productivity gaps
**Productivity gap** is defined as the difference between productivity at the plot level and the target productivity; it is the maximum value from zero and target productivity minus the productivity at plot level. The production gap is defined as the sum of the land productivity gaps of a particular crop over area. The potential increase in biomass/ yield production of a particular crop in an area of interest is calculated by adding the productivity gap across the area.