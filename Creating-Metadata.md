## How to create metadata for new StreamCat layers
**Required**
1. ArcMap
2. XSLT transform file (_currently located in..._`/StreamCat/FTP_Staging/Documentation/XMLs/XSLT_transform`)

####  Create/Edit from template
Create a new file by copying one of the `.xml`s in the parent directory from the one listed above and edit for the new layer.

####  Run the tool
Open ArcMap and from the top tab go to `Windows >> Search`
Search for `XSLT Transformation`
* use the file that you've edited in the `Source Metadata` input
* use the `FGDC Plus.xsl` in the XSLT input
* point the output file to the `/Documentation` directory in the Stream cat path above

Now, with the `.html` file created, there is one thing left to do.

#### Open in browser and save the file, replacing the original edited output

