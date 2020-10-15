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

Now, with the `.html` file created, there are a couple of things left to do.

#### Replace Glossary of Terms line
Open the output `.html` file, and search (ctrl + f) for `Glossary of Terms` which is located in the Astract and replace the entire line with the following text:

`</pre></div><div> class="md"><b>Glossary of Terms: <b><pre id="fixvalue">`

save and close.

#### Open in browser and save the file, replacing the original edited output

