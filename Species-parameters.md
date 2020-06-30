The *UVAFME2018_specieslist.csv* contains the species-level parameters for each species to be simulated. Most parameters can be determined from a literature review (see [Burns & Honkala 1990](https://www.srs.fs.usda.gov/pubs/misc/ag_654/table_of_contents.htm), for example).

The current parameters are as follows:

| Column Number  | Parameter Name | Description | Units |
| ------------- | ------------- |------------- | ------------- |
| 1  | **group**  | genus group number  | integer  | 
| 2 | **genus**  | genus of tree (scientific)  | character  | 
| 3 | **individual**  | individual species number within genus  | integer  | 
| 4 | **scientific_name**  | scientific name of species  | character  | 
| 5 | **english_name**  | common name of species  | character  | 
| 6 | **age_max**  | average maximum age  | years | 
| 7 | **dbh_max**  | average maximum diameter at breast height  | centimetres | 
| 8 | **ht_max**  | average maximum height  | meters |
| 9 | **s**  | initial height-DBH relationship  | m/cm |
| 10 | **g**  | growth parameter  |   | 
| 11 | **bulk**  | bulk density of wood  | t/m^3  | 
| 12 | **wind_prob**  | number of windthrow events in 1000 years  | 1000/WRI  | 
| 13 | **gcm_year**  | year to start climate change | years  |
