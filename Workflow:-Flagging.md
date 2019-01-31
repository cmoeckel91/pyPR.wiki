Presumably, your data have already been gone through the pipeline, and the first round of flagging has been applied. To check the quality of your data, there are a few options available. 

Check the pipeline output using the supplied html files using Firefox (Chrome and Safari have known problems). You'll find all the relevant information in the following path: <br/>
`<Path to measurement set>/pipeline-<date_of_observation>/html` <br/>
Navigate to the list by tasks, and locate hifv_plotsummary. These are the things you want to be looking for: 

* Calibrated Amplitude vs frequency on your calibrator. Compare the values to the [VLA calibrator manual]( http://www.vla.nrao.edu/astro/calib/manual/) and make sure the fluxes are within a factor of about two. There shouldn't be any outliers, with a smoothly varying flux profile. 
* The phase will be calibrated using self-cal so you can be more lenient. Nevertheless, large outliers on the scale of several tenth of degrees must be flagged as well. 

The flagging should not be done interactively much rather you should provide the information for the pipeline using the [Pipeline flagging template](https://science.nrao.edu/facilities/vla/data-processing/pipeline#section-17)

I developed software that facilitates the flagging process by producing statistics on the flagged baselines. 

1. Identify noisy data through [plotms](https://casa.nrao.edu/docs/TaskRef/plotms-task.html). I prefer calling plotms directly from the command line, instead of manually entering the information in the GUI, since the GUI is very unresponsive for large datasets. 
2. Do NOT set an iteraxis to spw, since it slows down the whole procedure substantially. 
3. Do NOT over-average, since this will hide your noisy baselines in the data 

'''

# Check if flagging worked 
yaxis 			= 'Amp' 
selectdata 		= True
spw				='1'
xaxis			= 'UVwave' 
vis             = 'MS/Jup_201701_x_band.ms' 
iteraxis       	=         'spw' 
coloraxis      	=         'antenna1' 
ydatacolumn    	= 'data'  
field 			= '1'
plotrange 		= [0,0,0,0]
averagedata    =       True 

avgchannel     =         ''        #  Average over channel (blank = False, otherwise value in channels)
avgtime        =         '60'        #  Average over time (blank = False, otherwise value in seconds)

plotms(vis=vis, selectdata = selectdata, spw=spw, yaxis=yaxis, xaxis=xaxis, iteraxis=iteraxis, coloraxis=coloraxis, ydatacolumn=ydatacolumn, field=field, plotrange=plotrange, averagedata=averagedata, avgchannel=avgchannel,avgtime=avgtime)
'''
