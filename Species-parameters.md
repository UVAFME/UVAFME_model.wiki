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
| 11 | **bulk**  | bulk density of wood  | tonnes/m<sup>3</sup> | 
| 12 | **D_L**  | scalar parameter for leaf area ~ D<sub>cbb</sub><sup>2</sup> |  | 
| 13 | **LMA**  | leaf mass per area | tonnes C/ha|
