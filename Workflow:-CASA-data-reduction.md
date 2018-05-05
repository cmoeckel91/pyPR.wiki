# Clean, Clean, TClean

## Check for additional sources in the map 
0. First check if there are any moons in the vicinity using the [ring-node](https://pds-rings.seti.org/tools/). 
1. In CASA run a `tclean` to determine the appropriate beamsize with only one iteration to make a dirty image, it will simultaneously give in the logger. Look for Bmin, Bmax in the logger's search function. 
2. Create a limb-darkened model in python with corresponding properties: 
    * Determine the time of the observation, and the beam size 
    * Follow the steps in [[Tutorials: Get started]] to create model including the header 
    * Use the flag `setimsize = 3000` to create model that includes a large part of the background 
3. Import the model in CASA using `importfits` 
4. Make a copy of the measurement set with an empty model column (model column cannot be overwritten) 
5. Transfer the model in the Fourier space and store it in the measurement set using CASA's `ft` 
6. Subtract the model from the data using CASA `uvsub` 
7. Run a test in CASA -`tclean` with `niter = 1` to test the agreement between model and data. Set `normtype=’flatsky’` to avoid primary beam effects. 
8. Return to python and use the `<Planet>.<Model>.shift(data,dx,dy)` functionality to shift the model accordingly by dx and dy pixel. 
9. Repeat steps 2-6 
10. Run tclean: 
     * `niter ~ 5000` 
     * set the cell size according to pyPR prediction (beam size/psfsampling) 
     * Multiscale cleaning = [0,3,10,30]
     * User mask set to interactive 
     * Set `normtype=’flatsky’` to avoid primary beam effects  
11. Use CASA's `viewer` to analyze the .image output 
12. Additional sources, such as Moons and background stars will show up as streaky patterns, somewhat resembling the VLA shape. 


Note you can check the model in plotms: 
* Plot`UVdist` vs `Amp` 
* In the axes you can select the data, and there chose the model coloumn 
* Don't average the data
 

## Self-calibration of the data
Copy the data from the time&frequency-averaged measurement set. **Make sure that you have not run uvsub, on your data, as it has modified the raw data.** It seems like you cannot overwrite a model, so it is better to copy the original data. 

1. Make model of the planet using, remember the size of the model and the corresponding imsize. That is the model should agree in dimension to the eventual tclean components. 
2. Find the reference antenna and the maximum baseline using [plotants](https://casa.nrao.edu/casadocs/casa-5.0.0/data-examination-and-editing/plotting-antenna-positions). Alternatively, you can use 'UVdist' vs 'amp' plot to find the maximum baseline, and the minimum baseline can reveal the central antennas.   
3. Make sure you have an empty model column and uncorrected data. Copy the limb-darkened model in the model column of the measurement set by running [importfits](https://casa.nrao.edu/casadocs-devel/stable/global-task-list/task_importfits/about) and then running [ft](https://casa.nrao.edu/Release3.3.0/docs/UserMan/UserManse31.html) which stores the Fourier transformed model in the column.  In later stages of the iteration, you can use the image that comes out of tclean, and ft into the model column. 
4. Run gaincal to correct phases:
    * solint: The time to average the fluctuations over. Start with ~scan length (~5 minutes), successively decrease (by a factor of 2) until about 10-20 seconds. For too small intervals, the SNR is too low to find a solution. 
    * calmode: Always use phase, amplitude calibration can cause considerable artifacts.  
    * gaintype: Chose which polarizations to use. Generally, for unpolarized data, you can combine them ('T'), otherwise use option ('G'). 
    * refant: Reference antenna, generally chose an antenna in the center.
    * uvrange: Start with 1/3 to 1/2 of the maximum baseline (`uvrange = '0~15000m'`)
    * combine: Atmospheric delays are frequency dependent, so it is not a good idea to combine them.  
5. Observe the performance using [plotcal](https://casa.nrao.edu/casadocs-devel/stable/global-task-list/task_plotcal/about). Phase variations should vary smoothly, otherwise, it indicates bad data.
6. If the solution's look smoothly varying, apply the calibration to the data set using [applycal](https://casa.nrao.edu/casadocs-devel/stable/global-task-list/task_applycal/about) which stores the data in the corrected data column.  
7. To always allow to go back, [mstransform](https://casa.nrao.edu/docs/taskref/mstransform-task.html) out the corrected data and save as a new measurement set. 
8. Return to point 2, and add the model again. After a few (~3) self-cals you can start calibrating on the clean image. For that run clean with increasing number of niterations, always use an image for startmodel. When starting to clean, use [briggs](https://casa.nrao.edu/Release4.1.0/doc/UserMan/UserMansu262.html) weighting with a robustness parameter closer to -0.5 (closer to uniform) and increase it towards 2.0 (natural). 

Self-calibration iteration guidelines: 

| Iteration     | calibration of| calibration on | `solint` | `uvrange` | comments |
| :------------ |:-------------:|:--------------:|:------:|:-------:|:--------:|
| 0             | phase         | ld-model       | 350 s  | 0~1/3 B_max|     | 
| 1             | phase         | ld-model       | 250 s  | 0~1/2 B_max|       | 
| 2             | phase         | cleaned components| 150 s |0~2/3 B_max|   ft the image into the model column | 

Often this is enough, only continue you when you get good solutions for your antennas. If your solutions do not show you considerable trend anymore, you start introducing noise in your data and your image quality deteriorates. 

| Iteration     | calibration of| calibration on | `solint` | `uvrange` | comments |
| :------------ |:-------------:|:--------------:|:------:|:-------:|:--------:|
| 3             | phase         | cleaned components| 75 s  | no restriction|    | 
| 4             | phase         | cleaned components| 50 s  | no restriction|    | 
| 5             | phase         | cleaned components| 25 s  | no restriction|    | 
| 6             | phase         | cleaned components| 15 s  | no restriction|    |
| 7             | phase         | cleaned components| 10 s  | no restriction|   |  



Observations:
* if there are too few solutions (even for only a few antennas) in plotcal, restrict the uvrange further. 
* gaincal does not always get better solution as you go along, keep on checking the residuals. The easiest way to do that is to use interactive cleaning and check if the RMS off the disk is reducing. 
* Check that your model is still up to date. Sometimes you might accidentally overwrite your limb-darkened model with tclean. 





Other great resources: 
* [NRAO presentation](https://science.nrao.edu/facilities/alma/naasc-workshops/nrao-cd-wm16/Selfcal_Madison.pdf) with walkthrough 
* [Casa guides](https://casaguides.nrao.edu/index.php/Self-Calibration_Template) has template available 
* [First look at Self Calibration](https://casaguides.nrao.edu/index.php/First_Look_at_Self_Calibration) very similar walkthrough 