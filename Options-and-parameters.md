PRAGA options and parameters are stored in the .ini file which is specified as `parameters_file` in the [project](https://github.com/ARPA-SIMC/PRAGA/wiki/Projects) file.


General options and parameters are editable by selecting Settings-->Parameters. 
* Quality
  * reference height for quality control: elevation (m asl) used as reference when using climatological values for quality control
  * difference in temperature in climatological control (suspect value): used by climatological quality control to mark as suspect data when comparing neighboring stations 
  * difference in temperature in climatological control (wrong value): used by climatological quality control to mark as wrong data when comparing neighboring stations 
  * instrumental maximum allowed relative humidity (%): maximum accepted value for relative humidity
* Meteo
  * minimum percentage of valid data (%): for data elaboration. When data availability in the requested period is below this threshold, result is NODATA
  * minimum value for valid precipitation (mm): in precipitation elaboration (interpolation, wet days count etc.) values below this threshold are treated as 0
  * threshold for Thom index: threshold for Thom discomfort index
  * Samani coefficient for ET0 computation: when using Hargreaves formulation for reference evapotranspiration
* Elaboration
  * maximum distance between points for anomaly (m): when computing climatological anomaly on points
  * maximum height difference between points for anomaly (m): when computing climatological anomaly on points
  * minimum coverage for grid computation (%): percentage of DEM cells for activation and elaboration on meteo grid cells
  * compute daily tmed from tmin and tmax when missing
  * compute Hargreaves-Samani ET0 when missing
  * automatically merge joint stations: in statistical meteorological series analysis, automatically merge series which are stored as joint stations