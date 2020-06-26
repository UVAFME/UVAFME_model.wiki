UVAFME is written in Fortran(90), and can be run on a Linux platform and easily compiled on a Linux system with the [ifort](https://software.intel.com/en-us/fortran-compilers) compiler. Each site simulated in UVAFME is independent from other sites. Thus, when simulating multiple sites, UVAFME runs them in succession. This setup means that UVAFME simulations may be run `interactively' (i.e. from an active command line session), or distributed across several linux nodes via a job manager such as SLURM.

--------

## Files needed to run UVAFME

In order to successfully run UVAFME, all the necessary files must be present in the correct directories and with the correct naming system. These files/folders must be present (though they need not be named as below):

* _UVAFME_vx_: the UVAFME executable file; the _vx_ denotes version

* _file_list.txt_: the text file that tells the model where the input/output directories are located
* **input_data**: the input directory/ies
* **output_data**: the output directory

These files and folders need not be all in the same directory, but you must be sure to specify where these folders are located in _file_list.txt_.

For a basic run, you must have these files present in the input directory:

  * _UVAFME2018_runtime.txt_
  * _UVAFME2018_rangelist.csv_
  * _UVAFME2018_specieslist.csv_
  * _UVAFME2018_litterpars.csv_
  * _UVAFME2018_climate.csv_
  * _UVAFME2018_climate_stddev.csv_
  * _UVAFME2018_climate_ex.csv_
  * _UVAFME2018_climate_ex_stddev.csv_
  * _UVAFME2018_sitelist.csv_
  * _UVAFME2018_site.csv_

See the [How To Guide](https://github.com/UVAFME/UVAFME_model/blob/main/Running_UVAFME.pdf) for more information about input/output files and parameterization.

--------

## Running the Model

After you have prepared your input files and are ready to run the program, use the command `./UVAFME_vx file_list.txt` in a terminal or command prompt window. This will run the model. Once the model has finished running, your output files will be in the **output_data** directory. 

See the [How To Guide](https://github.com/UVAFME/UVAFME_model/blob/main/Running_UVAFME.pdf) or the [website](https://uvafme.github.io/howtorun/) for more information.
