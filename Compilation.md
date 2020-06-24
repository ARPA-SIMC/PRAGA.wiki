* PRAGA uses Qt libraries (5.x or newer).
* PRAGA uses a modified version of [MapGraphics](https://github.com/raptorswing/MapGraphics) library. Before compiling makeall you have to compile the project `PRAGA/mapGraphics/MapGraphics.pro`
* PRAGA uses [NetCDF](https://www.unidata.ucar.edu/software/netcdf) library. On windows you have to download and install NetCDF 4.x (32 or 64 bit version consistent with your compiler) then set the installation path (for example: C:\Program Files\netCDF 4.7.1) in the system variable NC4_INSTALL_DIR 
* When all these dependencies are installed you can compile the project `PRAGA/makeall/makeall.pro`  
  