### Processing Steps

* Data source, date, units and resolution were recorded in a project tracking spreadsheet and verified.
* Projection of dataset verified as USGS Albers Equal Area Conic and projected if necessary
* Performed a visual inspection of dataset for gaps, edges other anomalous features. Verified how no-data values were represented and recoded values as no-data where appropriate (for instance, if no-data locations represented by 0's or -9999, these were converted to no-data values).
* Isolate catchments that exist on US border and clip them to the areas that exist within the US to calculate the percent full for these catchments.
* Ran zonal statistics python script (StreamCat.py) to calculate zonal statistics for all NHDPlusV2 catchments in each NHDPlusV2 Vector Processing Unit (VPU). Zonal statistics were perofrmed using either ZonalStatisticsAsTable, TabulateArea, or spatially joining vector point data to catchments. Each method applies to the type of landscape layer being evaluated, Continuous, Categorical, or Point. We also calculated the percent of each catchment that had coverage by a given landscape layer (i.e. was not null). These results are accumulated using the NHDPlusV2 flow table to summarize upstream catchment values and complete watershed values for the metric.
* Clean and standardize results of zonal statistics table from accumulation script / process (makeFinalTables.py). Clean up consisted of calculating mean value of metric per zone, renaming and sorting zonal statistics fields, and writing zonal results to .csv file.

### Table of sources

<!-- IMPORTANT: The header above acts as a link to the top of the page. -->
<!-- It is impossible to get a link to open in a new tab i.e. "target=_blank". -->

| MetricName            | MetricName            | MetricName            | Metric Name           |
| :---:                 | :---:                 | :---:                 | :---:                 |
| [NLCD](#NLCD)         | [EPA_FRS](#EPA_FRS)   | [AgDrain](#AgDrain)   |  [BDH](#BDH)          |
| [BFI](#BFI)           | [AgMidHiSlopes](#AgMidHiSlopes)| [Ag_N](#Ag_N) |[Aquifers](#Aquifers)|
| [Bedrock_perm](#Bedrock_perm)| [MTBS](#MTBS) | [Canal_Density](#Canal_Density)| [Coal_Mines](#Coal_Mines)|
| [Dams](#Dams)       | [PERMH](#)       | [Elevation](#Elevation)      | [Fire_Perimeters](#Fire_Perimeters)
| [Flow](#Flow)| [Forest_Loss](#Forest_Loss) | [GeoChemPhys](#GeoChemPhys) | [Impervious_Surfaces](#Impervious_Surfaces)  |
| [Kffact](#Kffact)  | [Lithology](#Lithology)  | [Mines](#Mines)  | [MODIS_irrigAg](#MODIS_irrigAg)  |                                                                      
| [NABD](#NABD)  | [NADP](#NADP)  | [NonAgIntodManagVeg](#NonAgIntodManagVeg)  | [Pestic97](#Pestic97)  |
| [PERMH](#PERMH)  | [PointN](#PointN)  | [Precip_Minus_EVT](#Precip_Minus_EVT)  | [PRISM](#PRISM)  |
| [Compton_Phos_Inputs](#Compton_Phos_Inputs)  | [fstfrz](#fstfrz)  | [geol_reedbush](#geol_reedbush)  | [lstfrz](#lstfrz)  |
| [pmax](#pmax)  | [pmin](#pmin)  | [PSUMPY_2008](#PSUMPY_2008)  | [PsumWs](#PsumWs)  |
| [RoadDensity](#RoadDensity)  | [RoadStreamCrossing](#RoadStreamCrossing)  | [RockN](#RockN)  | [Runoff](#Runoff)  |
| [Septic](#Septic)  | [STATSGO](#STATSGO)  | [sw_flux](#sw_flux)  | [TDEP](#TDEP)  |
|




### NLCD

[Download the NLCD](https://www.mrlc.gov/ "use CTRL/CMD + click to open in new tab")

The following bash script shows the way that the originally downloaded `.img` files from the nlcd were projected into `EPSG:5070` with considerations for `nodata`.

```
PROJ4="+proj=aea +lat_1=29.5 +lat_2=45.5 +lat_0=23 +lon_0=-96 +x_0=0\
         +y_0=0 +ellps=GRS80 +datum=NAD83 +units=m +no_defs"
gdal_translate \
	-a_srs "$PROJ4" \
	-a_nodata 0.0 \
	-co "NUM_THREADS=16" \
	-of GTiff \
	-co "COMPRESS=LZW" \
	-co "PREDICTOR=2" \
	-co "ZLEVEL=9" \
	"/path/to/downloaded/nlcd_<YEAR>_land_cover_l48_20210604.img" \
	"/path/to/finished/nlcd_<YEAR>_land_cover_l48_20210604.tif"

gdal_translate \
	-a_srs "$PROJ4" \
	-a_nodata 127.0 \ # NOTE: change in NODATA value
	-co "NUM_THREADS=16" \
	-of GTiff \
	-co "COMPRESS=LZW" \
	-co "PREDICTOR=2" \
	-co "ZLEVEL=9" \
	"/path/to/downloaded/nlcd_<YEAR>_impervious_l48_20210604.img" \
	"/path/to/finished/nlcd_<YEAR>_impervious_l48_20210604.tif"
```

[Back to top](#table-of-sources)

### AgDrain

#source not located

[Back to top](#table-of-sources)

### AgMidHiSlopes

% of the local catchment (Cat), and upstream watershed (Ws) classified as agriculture (NLCD classes 81 and 82) occurring on slopes ≥10%. Derived from the intersection of midslope_mask.tif with nlcd2006.tif

Source is NA-made in house

[Back to top](#table-of-sources)

### Ag_N

Agricultural Nitrogen

#Source not located

[Back to top](#table-of-sources)

### Aquifers

#Source not located

[Back to top](#table-of-sources)

### Bedrock_perm

#Source not located

[Back to top](#table-of-sources)

### Canal_Density

Density of NHDPlus line features classified as canal, ditch, or pipeline within the local catchment (Cat) and upstream watershed (Ws). 

#Source not located

[Back to top](#table-of-sources)

### Coal_Mines

Density of georeferenced coal mine sites (USTRAT.shp) within the local catchment (Cat) and upstream watershed (Ws).

[Download Coal Mines](http://ncrdspublic.er.usgs.gov/ncrds_data/)
 
[Back to top](#table-of-sources)
 
### Dams

Density of georeferenced dams within the local catchment (Cat) and upstream watershed (Ws).

From source: "National inventory of dams. US Army Corps of Engineers, Washington, DC.  (Available from: http://geo.usace.army.mil/pgis/f?p=397:1:0:) We used modified NID shapefile (NID download from  Army Corps in August 2010) and modified by Jeff Simley (head of NHD program).  Sites were modified to have their locations verified on NHDPlus stream reaches"
[Data downloaded from here](ftp://ftpext.usgs.gov/pub/er/va/reston/NAWQA_ENS/GIS_DATA/dams/) 

### Elevation

GIS raster of elevation values. Obtained from the NHDPlusV2 snapshot of the National Elevation Datasets (NED). Data are distributed through NHDPlusV2 website by HydroRegion.

#Source not located

[Back to top](#table-of-sources)

### Fire_Perimeters

#Source not located.

[Back to top](#table-of-sources)

### Flow
Flow Metrics
#Source not located

[Back to top](#table-of-sources)

### Forest_Loss

Percent Forest loss to fire.

[Link to data](https://www.sciencebase.gov/catalog/folder/4f4e4767e4b07f02db47e0af)

[Back to top](#table-of-sources)

### GeoChemPhys

Dataset consists of individual rasters, each describing a separate geochemical or geophysical attribute.

[Link to data](https://www.sciencebase.gov/catalog/item/53481333e4b06f6ce034aae7)

[Back to top](#table-of-sources)

### Impervious_Surfaces

Raster from the 2006 National Land Cover Dataset of the % of each 30-m pixel that is composed of impervious anthropogenic materials (e.g., parking surfaces, roads, building roofs). 

#Source did not exist, linked to mrlc site.

[Link to source](https://www.mrlc.gov/)

[Back to top](#table-of-sources)

### Kffact

Raster of mean surface soil erodibility factors (KFFACT) 

[Link to data](http://www.soilinfo.psu.edu/index.cgi?soil_data&conus&data_cov&k&methods)

[Back to top](#table-of-sources)

### Lithology

 GIS raster of 18 surficial lithology material classes for the conterminous USA that were derived based on the "texture, internal structure, thickness, and environment of deposition or formation of materials" (see http://rmgsc.cr.usgs.gov/ecosystems/usa.shtml)
 
[Link to data](	http://rmgsc.cr.usgs.gov/ecosystems/usa.shtml)

[Back to top](#table-of-sources)

### Mines

Shapefile of georeferenced locations (points) of mines and mineral plants in the USA that were considered active in 2003.

[Link to data](http://tin.er.usgs.gov/mineplant/)

[Back to top](#table-of-sources)

### MODIS_irrigAg

[Link to data](https://www.usgs.gov/data/moderate-resolution-imaging-spectroradiometer-modis-irrigated-agriculture-datasets)

[Back to top](#table-of-sources)

### NABD

Shapefile of the National Anthropogenic Barrier Dataset - Screened/cleaned version of the National Inventory of Dams (NID) that removed dams that have been decommissioned and duplicate records at state boundaries - The dataset contains two measures of reservoir volume: NID_stor and Norm_stor. The US Army Corps of Engineers defines these fields respectively as the maximum and typical volumes stored within reservoirs. The original volume units (acre-feet) were converted to cubic meters (acre-feet * 1233.48).

[Link to data](https://www.sciencebase.gov/catalog/item/512cf142e4b0855fde669828 https://www.sciencebase.gov/catalog/file/get/512cf142e4b0855fde669828)

[Back to top](#table-of-sources)

### NADP

National Atmospheric Deposition Program National Trends Network (NADP)

[Link to data](http://nadp.sws.uiuc.edu/ntn/annualmapsByYear.aspx)

[Back to top](#table-of-sources)

### NonAgIntodManagVeg

Nonnative vegetation landcover type reclassed from LANDFIRE Existing Vegetation Type (EVT), within catchment (Cat) and upstream watershed (Ws). 

#Source [broken](https://landfire.gov/NationalProductDescriptions22.php)

[Back to top](#table-of-sources)

### Pestic97

Sum of 219 major pesticide compounds allocated to agricultural land within each USA county. Although this dataset is referenced to 1997, it generally represents
a composite of estimated pesticide use during the mid to late 1990s.Derived from USGS grids available from: http://water.usgs.gov/GIS/metadata/usgswrd/XML/agpest97grd.xml.

[Link to data](http://water.usgs.gov/GIS/metadata/usgswrd/XML/agpest97grd.xml )

[Back to top](#table-of-sources)

### PERMH

#No source located

[Back to top](#table-of-sources)

### PointN

#No source located

[Back to top](#table-of-sources)

### Precip_Minus_EVT

#No source located

[Back to top](#table-of-sources)

### PRISM

[Link to data](https://prism.oregonstate.edu/recent/)

[Back to top](#table-of-sources)

### Compton_Phos_Inputs

#No source located.

[Back to top](#table-of-sources)

### fstfrz

#No source located.

[Back to top](#table-of-sources)

### geol_reedbush

#No source located.

[Back to top](#table-of-sources)

### lstfrz

#No source located.

[Back to top](#table-of-sources)

### pmax

#No source located.

[Back to top](#table-of-sources)

### pmin

#No source located.

[Back to top](#table-of-sources)

### PSUMPY_2008

#No source located.

[Back to top](#table-of-sources)

### PsumWs

#No source located.

[Back to top](#table-of-sources)

### RoadDensity

Raster of road density calculated using 2010 Census Tiger Line files and the ArcGIS Line Density tool

#I was unable to access source
[Link to data](ftp2.census.gov/geo/pvs/tiger2010st/)

[Back to top](#table-of-sources)

### RoadStreamCrossing

A binary raster of road and stream intersections, where 1 = intersection and 0 = no intersection. This raster was provided by James Falcone of the USGS
Source is NA - Made in house.

[Back to top](#table-of-sources)

### RockN

#No source located.

[Back to top](#table-of-sources)

### Runoff

Raster of estimated runoff between 1971-2000. This raster was provided by James Falcone of the USGS. For details on how the raster was developed see: McCabe GJ & Wolock DM (2011). Independent effects of temperature and precipitation on modeled runoff in the conterminous United States. Water Resources Research, W11522.

Source is NA - Internal FTP from James Falcone of USGS

[Back to top](#table-of-sources)

### Septic

#No source located.

[Back to top](#table-of-sources)

### STATSGO

State Soil Geographic Database - Mean of all clay, sand, perm, water table depth, organic matter (% by weight), depth to bedrock soils, and rock depth values within the local catchment (Cat) and upstream watershed (Ws).

Source is NA - Internal FTP from James Falcone of USGS

[Back to top](#table-of-sources)

### sw_flux

#No source located.

[Back to top](#table-of-sources)

### TDEP

#No source located.

[Back to top](#table-of-sources)





### MTBS

#### Description of how MTBS data was prepared for processing

The MTBS fire perimeter shapefile was converted to raster using GDAL and selecting out each year specifically to create the QAComplete raster for processing in StreamCat. Prior to this the `FILL_BIN` attribute was added and set to `1` for all rows.

```
gdal_rasterize \
	-a FILL_BIN \
	-te -2470965 186285 2419275 3621375 \
	-tr 30.0 30.0 \
	-ot Byte \
	-sql "SELECT * FROM mtbs_perims_DD_1984_2018_clip_AK_HI WHERE Year=2018" \
	-of GTiff \
	-co COMPRESS=LZW \
	-co PREDICTOR=2 \
	-co ZLEVEL=9 \
	L:/Priv/CORFiles/Geospatial_Library_Projects/StreamCat/LandscapeRasters/NeedsQA/mtbs_perims_DD_1984_2018_clip_AK_HI.shp \
	L:/Priv/CORFiles/Geospatial_Library_Projects/StreamCat/LandscapeRasters/QAComplete/MTBS_2018.tif
```

#### The BurnMosaics used for processing MTBS_Severity use raster math with the landmask.tif raster that we use in `LandscapeRasters/QAComplete/Masks` to maintain that NoData values exist only outside of the bounds of the conterminous US. For this we have used the RasterCalculator tool in ArcMap. Here is the equation for the year 2018. This will retain the positive values in the original download and burn a 0 value for any cell that lies within the conterminous US. The CopyRaster tool was then used to convert the result of this RasterCalculator from 16-bit data type down to 8-bit.

```
(Con(IsNull("land_mask.tif"),255, "land_mask.tif") & Con("land_mask.tif" == 1, 0)) + Con(IsNull("mtbs_CONUS_2018.tif"),0,"mtbs_CONUS_2018.tif")
```

[Back to top](#table-of-sources)


## BFI 

[Download BFI](http://water.usgs.gov/GIS/metadata/usgswrd/XML/bfi48grd.xml)


```
DL_DIR="L:/Priv/CORFiles/Geospatial_Library_Resource/PHYSICAL/LAND_USE_LAND_COVER/NLCD/nlcd2019"
SC_DIR="L:/Priv/CORFiles/Geospatial_Library_Projects/StreamCat/LandscapeRasters"

function projectRaster {
    for i in $@
    do
        if [ ! -f "${SC_DIR}/QAComplete/nlcd_${i}_land_cover_l48_20210604.tif" ]; then
            echo landcover $i
            gdal_translate -a_srs "+proj=aea +lat_1=29.5 +lat_2=45.5 +lat_0=23 +lon_0=-96 +x_0=0 +y_0=0 +ellps=GRS80 +datum=NAD83 +units=m +no_defs" \
                -a_nodata 0.0 -of GTiff -co "COMPRESS=LZW" -co "PREDICTOR=2" -co "ZLEVEL=9" \
                "${DL_DIR}/nlcd_${i}_land_cover_l48_20210604.img" \
                "${SC_DIR}/QAComplete/nlcd_${i}_land_cover_l48_20210604.tif"
        fi

        if [ ! -f "${SC_DIR}/QAComplete/nlcd_${i}_impervious_l48_20210604.tif" ]; then
            echo imperviousness $i
            gdal_translate -a_srs "+proj=aea +lat_1=29.5 +lat_2=45.5 +lat_0=23 +lon_0=-96 +x_0=0 +y_0=0 +ellps=GRS80 +datum=NAD83 +units=m +no_defs" \
                -a_nodata 127.0 -of GTiff -co "NUM_THREADS=16" -co "COMPRESS=LZW" -co "PREDICTOR=2" -co "ZLEVEL=9" \
                "${DL_DIR}/nlcd_${i}_impervious_l48_20210604.img" \
                "${SC_DIR}/QAComplete/nlcd_${i}_impervious_l48_20210604.tif"
        fi
    done
}
projectRaster 2001 2004 2006 2008 2011 2013 2016 2019
```

[Back to top](#table-of-sources)

## EPA_FRS

[Download EPA_FRS](https://www.epa.gov/frs/geospatial-data-download-service)

The Facitlity Registry Service geodatabase was downloaded into our OriginalDownloads folder and the following layers were exported into QAComplete as point files projected into EPSG:5070:

    * NPDES_Major
    * Superfund (labelled SEMS in GDB)
    * TRI

[Back to top](#table-of-sources)


## PERMH

### Description of how MTBS data was prepared for processing

The MTBS fire perimeter shapefile was converted to raster using GDAL and selecting out each year specifically to create the QAComplete raster for processing in StreamCat. Prior to this the `FILL_BIN` attribute was added and set to `1` for all rows.

```
	gdal_rasterize \
		-a FILL_BIN \
		-te -2470965 186285 2419275 3621375 \
		-tr 30.0 30.0 \
		-ot Byte \
		-sql "SELECT * FROM mtbs_perims_DD_1984_2018_clip_AK_HI WHERE Year=2018" \
		-of GTiff \
		-co COMPRESS=LZW \
		-co PREDICTOR=2 \
		-co ZLEVEL=9 \
		L:/Priv/CORFiles/Geospatial_Library_Projects/StreamCat/LandscapeRasters/NeedsQA/mtbs_perims_DD_1984_2018_clip_AK_HI.shp \
		L:/Priv/CORFiles/Geospatial_Library_Projects/StreamCat/LandscapeRasters/QAComplete/MTBS_2018.tif
```

#### The BurnMosaics used for processing MTBS_Severity use raster math with the landmask.tif raster that we use in `LandscapeRasters/QAComplete/Masks` to maintain that NoData values exist only outside of the bounds of the conterminous US. For this we have used the RasterCalculator tool in ArcMap. Here is the equation for the year 2018. This will retain the positive values in the original download and burn a 0 value for any cell that lies within the conterminous US. The CopyRaster tool was then used to convert the result of this RasterCalculator from 16-bit data type down to 8-bit.

```
(Con(IsNull("land_mask.tif"),255, "land_mask.tif") & Con("land_mask.tif" == 1, 0)) + Con(IsNull("mtbs_CONUS_2018.tif"),0,"mtbs_CONUS_2018.tif")
```

[Back to top](#table-of-sources)
