# Minimum working example (mwe) 
Example values, for X-band, in January 2017.  

`from pyPR.PlanetGeometry import Planet, Model `<br/>
`Jupiter = Planet('Jupiter')`<br/>
`Jupiter.mwe()`<br/>
`Jupiter.initmodel('Model')`<br/>
`Jupiter.Model.mwe()`<br/>
`Jupiter.Model.plot()`<br/>

# Basic functionalities
To get started initiate a class called Jupiter:<br/> 
`import numpy as np`<br/>
`import pyPR `<br/>
`from pyPR.PlanetGeometry import Planet, Model `<br/>
`tstart = '2017-02-02 08:24'; tend = '2017-02-02 08:25';nstep = 1;`<br/>
`Jupiter = Planet('Jupiter')`<br/>
`Jupiter.ephemeris(tstart,tend,nstep)`<br/>


# Generate the model for CASA
Generate a model of the Jupiter brightness, and let pyPR compute the idea size for CASA clean. Use the `setimsize` keyword.<br/> 
`Jupiter.initmodel('Model')` <br/>
`nu = 22e9; T = 132.7; p = np.array([0.075,0.065]); beamsize = 0.8`<br/>
`Jupiter.Model.parameter(nu,T,p,)`<br/>
`Jupiter.Model.gen_casa(beamsize)`<br/>


# Generate a general model 
This functionally generates a model in units of brightness temperature for the given imsize and scalefactor parameters. <br/>
The imsize decides the pixel count of the model, whereas the scalefactor (between 0<x<1) determines the fraction of the planet. <br/>  

`import numpy as np`<br/>
`import pyPR`<br/>
`from pyPR.PlanetGeometry import Planet, Model`<br/>
`GenModel = Model('Jupiter')`<br/> 
`ang_diam = 40; radius = np.array([ 71492.,  66854.,  71492.]);`<br/> 
`ob_lat = np.array([-3.4]); np_ang = np.array([23.226])`<br/> 
`GenModel.gen_casa_input(ang_diam,radius,ob_lat,np_ang)`<br/> 

`nu = 22e9; T = 132.7; p = np.array([0.075,0.065]);`<br/>
`imsize = 1000; planetsize = 100;`<br/>
`GenModel.parameter(nu,T,p,)`<br/>
`GenModel.gen_general(imsize,planetsize)`<br/>
`GenModel.plot()`<br/>

# Plot the model 
`Jupiter.Model.plot()`<br/>

# Export the model 
`Jupiter.Model.exportasfits(<outputname>))`<br/>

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
