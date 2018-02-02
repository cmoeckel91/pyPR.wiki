Presumably, your data have already been gone through the pipeline, and the first round of flagging has been applied. To check the quality of your data, there are a few options available. 

The functionality for plotting the raw data, [plotms](https://casa.nrao.edu/casadocs/casa-5.1.0/data-examination-and-editing/using-plotms-to-plot-and-edit-visibilities-and-calibration-tables) has a graphical user interface. To shorten the startup of the plotms GUI, make sure to have no entries for vis: `vis = '' `. 

# plotms 
 The GUI has the following options to chose from: 
* Data: On the left-hand side of the GUI, you can choose the measurement set. For a more concise overview, it is recommended to average over large number of channels (1e5 to average over all of them) and average in time (30s).
* Axes: chose the corresponding axis. The common culprits are time, frequency, UVdist and Amp. 
* Page: This allows you to iterate over certain data. The green button on the bottom right allows you to cycle. 
* Display: Colorize by different data axis and allows you to show flagged points. 
* if you want to locate a point, click the rectangular box with the green plus, enclose the point you are interested in, and click the button with a magnifying glass on top of a sheet. 
 
**UV-dist vs Amp** <br/>
The first plot is UV dist vs amplitude colorized by antenna or time. For an extended source, it should look like a Bessel function, with noise causing significant deviations from a Bessel function. RFI will show up as spikes on top of the bessel function, additional sources in the view will look like a smaller Bessel functions. 

**Time vs Amp** <br/>
Colorized by spectral window (spw) allows for identifying possible RFI which is frequency and time-dependent. 

** Amp vs frequency** <br/>
Colorized by Antenna, this lets you easily identify RFI, as it will only be present in certain frequency channels. Don't average over channels, as you might remove good data points because of a few outliers.  

# Flagging RFI 
When flagging data, make sure to give it a version name. This allows you to restore the flags which are backed up under <measurementset.ms>.flagversion
 