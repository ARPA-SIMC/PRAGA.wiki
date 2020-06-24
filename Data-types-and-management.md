PRAGA supports two main meteorological data types: point data and gridded data. Several gridding procedures are included for interpolating point data to gridded datasets. Point and gridded data share climatological analysis tools and most of the statistics tools. Two data frequencies are currently supported: hourly and daily. 

## Point data
PRAGA currently imports data from ARPAE-SIMC sources: [Arkimet](https://github.com/ARPA-SIMC/arkimet). Data are locally stored in SQLite databases. PRAGA can create new point databases using the template `/DATA/TEMPLATE/template_meteo.db`

## Gridded data
Gridded data are stored in MySQL databases. Grid datasets are managed by PRAGA by using XML files, which contain information on database server, grid geometry, and data structures for each data frequency. Examples of XML file are found in the the distribution [meteogrid folder](https://github.com/ARPA-SIMC/PRAGA/tree/master/DATA/METEOGRID). PRAGA contains several function to interpolate point data to grid (gridding), using spatial interpolation specifically devised for each variable. See [Gridding documentation](https://github.com/ARPA-SIMC/PRAGA/wiki/Gridding) for a more detailed documentation.
