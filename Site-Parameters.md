The UVAFME site parameters are read into the model via the _UVAFME2018_site.csv_ and the _UVAFME2018_sitelist.csv_.

## Sitelist file
The sitelist file sets up the sites to be run in a simulation, as well as site-specific parameters that you may want to change on the fly. This setup allows the sites to be parameterized with "base" conditions in the site file, and then run with different conditions via the sitelist file. You can also run the same site multiple times with different altered parameters via the sitelist file.

The sitelist file must have the site IDs of each site to be run present in the **site** column (first column). All other columns may be left blank to use the default/base parameters in the site file. 

*Note: make sure you set the blank columns as blank, not 'NA' or some other NA-signifying value as UVAFME will not be able to read this, and you will get an I/O Syntax Error.*

## Site file
The site file contains site-specific parameters for each site. The **site** column must match those set up in the sitelist file and in all other input files.

The current parameters are as follows:

| Column Number  | Parameter Name | Description | Units | Potential Source |
| ------------- | ------------- |------------- | ------------- | -------------|
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
