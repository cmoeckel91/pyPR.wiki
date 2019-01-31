Presumably, your data have already been gone through the pipeline, and the first round of flagging has been applied. To check the quality of your data, there are a few options available. 

Check the pipeline output using the supplied html files using Firefox (Chrome and Safari have known problems). You'll find all the relevant information in the following path: <br/>
`<Path to measurement set>/pipeline-<date_of_observation>/html` <br/>
Navigate to the list by tasks, and locate hifv_plotsummary. These are the things you want to be looking for: 

* Calibrated Amplitude vs frequency on your calibrator. Compare the values to the [VLA calibrator manual]( http://www.vla.nrao.edu/astro/calib/manual/) and make sure the fluxes are within a factor of about two. There shouldn't be any outliers, with a smoothly varying flux profile. 
* The phase will be calibrated using self-cal so you can be more lenient. Nevertheless, large outliers on the scale of several tenth of degrees must be flagged as well. 

The flagging should not be done interactively much rather you should provide the information for the pipeline using the [Pipeline flagging template](https://science.nrao.edu/facilities/vla/data-processing/pipeline#section-17)

## Identifying flags in plotms
I developed software that facilitates the flagging process by producing statistics on the flagged baselines. The first step requires finding noisy data and finding their commonalities; often there are only a few baselines that affect the data.   

1. For best results, start a new CASA session, since we will be using the casalogger for our purposes.  
2. Identify noisy data through [plotms](https://casa.nrao.edu/docs/TaskRef/plotms-task.html). I prefer calling plotms directly from the command line, instead of manually entering the information in the GUI, since the GUI is very unresponsive for large datasets. 
3. Do **NOT** set an iteraxis to spw, since it slows down the whole procedure substantially. Instead select one spw and go through them manually. 
4. Do **NOT** over-average, since this will hide your noisy baselines in the data 


```python 
vis             = 'MS/Jup_201701_x_band.ms' 
xaxis		= 'UVwave' 
yaxis 		= 'Amp' 
selectdata 	= True
spw		= '1'


iteraxis       	= '' 
coloraxis      	= 'antenna1' 
ydatacolumn    	= 'data'  
field 		= '1'
plotrange 	= [0,0,0,0]
averagedata     = True 

avgchannel     = '' 
avgtime        = '60'   
plotms(vis=vis, selectdata = selectdata, spw=spw, yaxis=yaxis, xaxis=xaxis, 
iteraxis=iteraxis, coloraxis=coloraxis, ydatacolumn=ydatacolumn, field=field, 
plotrange=plotrange, averagedata=averagedata, avgchannel=avgchannel,avgtime=avgtime)
```

## Locating noisy data 
1. Once the Bessel function shows up (Plotting takes time), noisy data will appear above the typical Bessel function. Remember that your planetary signal is strong, so you won't flag actual data if it exceeds your amplitudes by more than a few percents. 
2. `coloraxis      	= 'antenna1' ` assures that individual baselines are color-coded, and there should be few but prominent spikes in certain colors. 
3. In the plotms there is a functionality to draw boxes (a rectenangle with a green plus in the bottom right corner). Draw small boxes in the regions where you find the noise. Do **NOT** draw large boxes as there is a limit of 1000 points that can be located, and this will require a few rounds of extra flagging otherwise. Instead identify a spike, and draw a box that captures about 50 points. 
4. Once boxes have captured the majority of the noisy baselines, click the locate button (White sheet of paper with a magnifying glass). The logger will now find the corresponding information for the flagged baselines. 
5. The last line of the logger will indicate how many baselines were identified. Hopefully, the number is below 1000. 

## Walking through the spw space 
1. Manually change the spw on the left hand side on the GUI of plotms. This way the boxes that were drawn initially are conserved, and redrawing them won't take an eternity. 
2. Continue until all spw have been inspected. At times the interface appears frozen, but will continue to respond with the patience of a Buddhist. 
3. Close the casa session and find the casa-logger file in the folder that casa was executed in. `ls -lt` sorts the directory by date, and the casa-logger file should be file that was modified last.  

## Producing the flag statistics 
1. Copy the logger file to a different working directory, where you run your pyPR code. Start up IPython/python in the folder where the pyPR folder sits. 
2. Use flagstatiscs in CASAtools, and provide the path and the name of the log file to do the dirty work for you. `minfreq=x` is the keyword used to ignore baselines with less than x baselines flagged. `targetfieldID=0` use this in order to make sure you are not flagging also the calibrators. Can be found in the listobs.

```
import CASAtools as ct 
logger = [pathlog+'casa-20190116-230013.log',]
flags  = ct.locate2template(logger, 'automatedflags.txt') 
ct.flagstatistics(flags,minfreq=10,targetfieldID=0) 
```

3. The code will run and return a histogram for each spw with most affected baselines. spw = '-1' is just a sum over all spw, but there is also a colored histogram to provide a better understanding of what is happening.  

4. At the same time, it will output text to the terminal that can be copy-pasted into a text file (flags.txt), which automatically flags the affected baselines above the chosen minfreq. I generally first set minfreq to 0 and then find a good cut off based on the histogram, and rerun the code with a better minfreq. 

## Apply flags in Casa 
1. First create a flagversion snapshot: e.g.<br/>
    `flagmanager(vis = vis, versionname='Manual_pyPR_flags',comment='Based on pyPR.CASAtools.flagstatistics, iteration 1',mode='save')` 
2. Run a test run to see how much is flagged by using the action = 'calculate' option. It will go through the measurement set and give a percentage of flagged data at the end: <br/>
    `flagdata(vis = vis, mode='list', inpfile='Flags/flags.txt',action='calculate' )`
3. If happy with the results, apply the flags: <br/>
    `flagdata(vis = vis, mode='list', inpfile='Flags/flags.txt',action='apply' )`