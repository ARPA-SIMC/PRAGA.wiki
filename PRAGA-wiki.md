### **Overview**

PRAGA is a geographical application for climatological, meteorological and agrometeorological analysis. It manages point and gridded dataset, and it enables gridding point data by using interpolation procedures contained in agrolib interpolation library. The most relevant agroclimatological variables are managed (air temperature, precipitation, air relative humidity, solar radiation, wind intensity and direction, reference evapotranspiration, leaf wetness). It uses specific widgets and libraries for visualizing data on maps and graphs.

Currently PRAGA imports only data from ARPAE-SIMC sources: [Arkimet](https://github.com/ARPA-SIMC/arkimet) for meteo points, ERG-5 (Emilia-Romagna Grid at 5x5km) as meteo grid.  

However you can create a new meteo point (SQLite database) following the scheme of: `/DATA/TEMPLATE/template_meteo.db`

![](https://github.com/ftomei/PRAGA/blob/master/DOC/img/PRAGA_screenshot.png)

## How to compile PRAGA
* PRAGA uses Qt libraries (5.x or newer).
* PRAGA uses a modified version of [MapGraphics](https://github.com/raptorswing/MapGraphics) library. Before compiling makeall you have to compile the project `PRAGA/mapGraphics/MapGraphics.pro`
* PRAGA uses [NetCDF](https://www.unidata.ucar.edu/software/netcdf) library. On windows you have to download and install NetCDF 4.x (32 or 64 bit version consistent with your compiler) then set the installation path (for example: C:\Program Files\netCDF 4.7.1) in the system variable NC4_INSTALL_DIR 
* When all these dependencies are installed you can compile the project `PRAGA/makeall/makeall.pro`  
  
## PRAGA libraries scheme
![](https://github.com/ftomei/PRAGA/blob/master/DOC/img/PRAGA_scheme.png)
