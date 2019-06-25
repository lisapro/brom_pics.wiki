If you want to use BROM pictures for executable you have to download BROM_PICS.exe from the [release](https://github.com/lisapro/brom_pics/releases/tag/v1.2.0-alpha).

Then you have two options: 

1. Run BROM_PICS.exe and choose NetCDF file you want to visualize (only BROM model output files are supported)
1. Click on the NetCDF and choose (Open with...), navigate to BROM_PICS.exe 
1. [How to use the program interface ](https://github.com/lisapro/brom_pics/wiki/Buttons-and-Properties) 

***

The executable file was created using [Auto PY to EXE python library](https://pypi.org/project/auto-py-to-exe/)

_Configuration_ :
 
"onefile":true, 
"console":false,
"main file" : main.py,
"additional_files": all_year_1d.py,dist_plot.py,dist_time.py, fluxes_plot.py, help_dialog.py, messages.py, readdata.py, time_plot.py
