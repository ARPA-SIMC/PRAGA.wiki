Projects are collections of data, options and parameters and are a useful way to handle with different data sources. A project is physically a .ini file containing several information on data sources and paths. In the following an example of project .ini file:

***

[settings]
parameters_file=./SETTINGS/parameters.ini
log_file=logERG5.txt

[location]
lat=44.5
lon=11.35
utm_zone=32
time_zone=1
is_utc=true

[project]
name=ERG5 v2.0
dem=../../DEM/DEM_ER_bacini_500m.flt
meteo_points=../../METEOPOINT/dbERG5.db
meteo_grid=../../METEOGRID/DBGridXML_ERG5_v2.1.xml
load_grid_data_at_start=false
