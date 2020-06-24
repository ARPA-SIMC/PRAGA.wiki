* PRAGA uses Qt libraries (5.x or newer).
* PRAGA uses a modified version of [MapGraphics](https://github.com/raptorswing/MapGraphics) library. Compile `PRAGA/mapGraphics/MapGraphics.pro`
* PRAGA uses [NetCDF](https://www.unidata.ucar.edu/software/netcdf) library. On Windows download and install NetCDF 4.x (32 or 64 bit version, depending on your compiler), then set Netcdf installation path (e.g `C:\Program Files\netCDF 4.7.1`) in `NC4_INSTALL_DIR` system variable 
* finally, compile `PRAGA/makeall/makeall.pro`
  