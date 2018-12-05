You can download the code following [instructions](https://github.com/lisapro/brom_pics/wiki/Using-the-program,-requirements).


* Run the ***main.py*** module and you will get the file dialog
* Choose the NetCDF file you want to visualize 
* The program is open (screenshot below)  
* Choose the variable from the panel on the left


## Buttons: 
* **Fluxes SWI**: Click to get the graph, showing time-dependent changes of fluxes at the Sediment-Water Interface 
* **Time: All year**: Click to get the color plot,  x - time, y- depth 
* **Time: Last year**: Click to get the color plot for the last year of calculations,  x - time, y- depth 
* **Transect 1 Day**: Click to get the color plot for the chosen day of calculations,  x - distance, y- depth 

## Properties:


 **Colour map limits** 
  * **Change limits** - If the checkbox is checked, the program takes manually define colormap limits
  * **Exact limits** - If the checkbox is checked, the program will not round the limits of colormap
  * **min water, max water, min sediment, max sediment** - Specify limits here. Use dot "." as the decimal separator. All limits must be specified 

**Distance axis** 
  * **Column** - Choose column to plot time-series for. Property is applicable to the 2-dimensional version of BROM.
The numbering of columns starts from 0. 

**Time axis**
  * **cmap water and cmap sed** - Choose colormap for sediment and water plots. By default, the limits on color maps are different for sediment and water media (according to maximum and minimum concentrations there) since concentrations and their gradients are very different. Sometimes it makes sense to have different colormaps to py attention that the ranges are different. 
  * **start and stop** - Choose the time period you want to visualize. Specify the first and last day of the plot (in number of days since the beginning of the calculations)
 
**Fluxes properties**
  * **Reverse flux axis** 
  * **Use manual limits for flux axis** 
  * **Min flux axis, Max flux axis** 

**Properties**

***
![](https://github.com/lisapro/brom_scheme/blob/master/2018-12-03_14-49-03.png)





