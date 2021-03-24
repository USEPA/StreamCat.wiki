## Description of how MTBS data was prepared for processing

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