You can download the code following [instructions](https://github.com/lisapro/brom_pics/wiki/Using-the-program,-requirements) or run the program from the [executable file](https://github.com/lisapro/brom_pics/wiki/How-to-use-the-program-from-Windows-Executable-file)

* Run the program
* Navigate to the NetCDF file you want to visualize 
* The program is open (screenshot below)  
* Choose the variable from the panel on the left
* Click on one of the buttons to show the plot 
* Save Figure 

## Plot figure :
 
Click on one of the buttons to show the plot:
 
* **Fluxes SWI**: Click to get the graph, showing time-dependent changes of fluxes at the Sediment-Water Interface 
 Positive values - downward direction. Fluxes to the sediment are filled with brown color, to water - with blue color.
 The function takes 'start' and 'stop' values as parameters.  
* **Time: All year**: Click to get the color plot,  x - time, y- depth. The function takes 'start' and 'stop' values as parameters.  
* **Time: Last year**: Click to get the color plot for the last year of calculations,  x - time, y- depth 
* **Transect 1 Day**: Click to get the color plot for the chosen day of calculations,  x - distance, y- depth.
The function plots the data from the 'start' day (check Time axis properties)

## Save Figure 
![](https://github.com/lisapro/brom_scheme/blob/master/2018-12-07_12-58-44.png)
* Click on button 'Save Figure'
* Choose format (.png,.pdf,.eps etc.) 


## Figure adjustments:

 **Colour map limits**

![](https://github.com/lisapro/brom_scheme/blob/master/2018-12-07_12-58-12.png)
  * **Change limits** - If the checkbox is checked, the program takes manually define colormap limits
  * **Exact limits** - If the checkbox is checked, the program will not round the limits of colormap
  * **min water, max water, min sediment, max sediment** - Specify limits here. Use dot "." as the decimal separator. All limits must be specified 

**Distance axis** 

![](https://github.com/lisapro/brom_scheme/blob/master/2018-12-07_12-58-24.png)
  * **Column** - Choose column to plot time-series for. Property is applicable to the 2-dimensional version of BROM.
The numbering of columns starts from 0. 

**Time axis**

![](https://github.com/lisapro/brom_scheme/blob/master/timeaxis.png)
  * **cmap water and cmap sed** - Choose colormap for sediment and water plots. By default, the limits on color maps are different for sediment and water media (according to maximum and minimum concentrations there) since concentrations and their gradients are very different. Sometimes it makes sense to have different colormaps to py attention that the ranges are different. 
  * **start and stop** - Choose the time period you want to visualize. Specify the first and last day of the plot (in number of days since the beginning of the calculations)
 
**Fluxes properties**

![](https://github.com/lisapro/brom_scheme/blob/master/fluxesprop.png)

  * **Reverse flux axis** - Reverse y axis
  * **Use manual limits for flux axis** 
  * **Min flux axis, Max flux axis** 

**Properties**

![](https://github.com/lisapro/brom_scheme/blob/master/properties.png)
  * **Draw year lines** - Show vertical line at the end of each year 
  * **Format time axis** - Show labels for time axis in datetime formate. Default format - days
  * **Interpolate** - Interpolate values, works for "Timeseries" and "Transect"

## Error messages

***
![](https://github.com/lisapro/brom_scheme/blob/master/2018-12-03_14-49-03.png)





