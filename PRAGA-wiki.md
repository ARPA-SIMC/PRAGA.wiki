### **PRogram for AGrometeorological Analysis**
PRAGA is a geographical application for agrometeorological and climatic analyses.  
Currently PRAGA imports only data from ARPAE-SIMC sources: [Arkimet](https://github.com/ARPA-SIMC/arkimet) for meteo points, ERG-5 (Emilia-Romagna Grid at 5x5km) as meteo grid.  

However you can create a new meteo point (SQLite database) following the scheme of: `/DATA/TEMPLATE/template_meteo.db`

![](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/DOC/img/PRAGA_screenshot.png)

## How to compile PRAGA
* PRAGA uses Qt libraries (5.x or newer).
* PRAGA uses a modified version of [MapGraphics](https://github.com/raptorswing/MapGraphics) library. Before compiling PRAGA you have to compile the project [CRITERIA3D/MapGraphics](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/mapGraphics)
* PRAGA uses [NetCDF](https://www.unidata.ucar.edu/software/netcdf) library. On windows you have to download and install NetCDF 4.x, then set the installation path in the system variable $NC4_INSTALL_DIR 
* When these dependencies are installed you can compile the project [CRITERIA3D/bin/Makeall_PRAGA](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/bin/Makeall_PRAGA)  
  
## PRAGA libraries scheme
![](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/DOC/img/PRAGA_scheme.png)
