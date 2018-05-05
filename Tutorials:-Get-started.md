# Minimum working example (mwe) 
Generate and plot a model, to test the functionality for the following preset values:

* `planetname = 'Jupiter' # Planet name` 
* `tobs='2017-02-02 06:32:49' # Observation time`
* `nu = 22e9; # (Hz) Observation frequency` 
* `T = 132.7; # (K) Disk averaged brightness temperature`
* `p = np.array([0.075,0.065]) # (-) Limb darkening coefficient E-W, N-S`
* `beamsize = 0.7 # Beamsize used for determining the resolution`

Each of the above arguments can be modified, if no entries are given to mwe, the function uses above arguments. <br/>

`from pyPR.PlanetGeometry import * `<br/>
`mwe() # Generates a planet brightness model`<br/>

# Advanced functionalities
To get started initiate a class called Jupiter for a given observation time (or observation range).  <br/> 
`from pyPR.PlanetGeometry import * `<br/>
`tobs = '2017-02-02 06:32:49'`<br/>
`Jupiter = Planet('Jupiter')`<br/>
`Jupiter.ephemeris(tobs)`<br/>

# Generate a model for CASA
After initiating a planet with the above functionalties, you can then generate a model of the Jupiter brightness, and let pyPR compute the idea size for CASA clean. The beamsize is used to determine the pixel-to-arcsecond conversion sampling about 5 pixels in the main beam. The following keywords can be updated in gen_cas <br/> 
* `psfsampling = 5` This sets the sampling for the beam, the higher, the more sampling per beam
* `beamsize = 0.7` Size of the beam primary beam. The beamsize divided by the psfsampling determines the resolution (in this example 0.14 " per pixel) 
* `setimsize = 1000` Instead of computing an appropriate image size, this keywords let's you set pre-define the size.

* `Jansky = False` Output the model in brightness temperature. By default the model outputs in Jansky/beam
 
`Jupiter.initmodel('Model')` <br/>
`nu = 22e9; T = 132.7; p = np.array([0.075,0.065]); beam = 0.7`<br/>
`Jupiter.Model.gen_casa(nu,T,p,beamsize = beam)`<br/>
<br/>

alternatively for a custome image size in units brightness temperature.  <br/>
`Jupiter.Model.gen_casa(nu,T,p,beamsize = beam,setimsize = 1000, Jansky = False)`<br/>



# Plot the model 
`Jupiter.Model.plot(Jupiter.Model.data)`<br/>

# Adjust the center of the model 
Thiss will shift the center by 10 pixels in the right ascension, and by 10 pixels in the declination. 
`Jupiter.Model.shift_center(10,10)` 

# Export the model 
Export the model data to a FITS file, including the header. The functionality for exporting the model in brightness temperature is still in development. 
`Jupiter.Model.exportasfits(Jupiter.Model.data, exportname = 'output',units = 'Jy/pixel')`<br/>

# Produce a cut through the model 
`import numpy as np`<br/>
`import matplotlib.pyplot as plt `<br/>
`N = Jupiter.Model.model.shape[0]`<br/>
`plt.plot(Jupiter.Model.model[:,np.int(N/2)],label=('North-South'))`<br/>
`plt.plot(Jupiter.Model.model[np.int(N/2),:],label=('East-West'))`<br/>
`plt.legend()`<br/>
`plt.ylabel('Brightness temperature')`<br/>
`plt.ion()`<br/>
`plt.show()`<br/>


# Generate a general model without internet access
This functionally generates a model in units of brightness temperature for the given imsize and scalefactor parameters. <br/>
The imsize decides the pixel count of the model, whereas the scalefactor (between 0<x<1) determines the fraction of the planet. <br/>  

`from pyPR.PlanetGeometry import *`<br/>
`GenModel = Model('Jupiter')`<br/> 
`radius = np.array([ 71492.,  66854.,  71492.]); `<br/>   
`nu = 22e9; T = 132.7; p = np.array([0.075,0.065]);`<br/>
`imsize = 1000; planetsize = 1000`<br/>
`GenModel.gen_general(nu,T,p,radius,imsize,planetsize)`<br/>
`GenModel.plot(GenModel.data)`<br/>