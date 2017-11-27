This tutorial gives an overview on how to use some basic functionalities

Open up terminal, activate your phtyon 3 environment (>3.x) <br/>
`source activate <py3x env>` <br/> 

Open python/Ipython ideally <br/>
`ipython`

To get started introduce often used functionalities:<br/> 
`import numpy as np` <br/>
`import pyPR ` <br/>
`from pyPR import PlanetGeometry `<br/>
`Jupiter = PlanetGeometry.Planet('Jupiter')`<br/>
# Generate the model for CASA
`tstart = '2017-02-02 08:24'`<br/>
`tend = '2017-02-02 08:25'`<br/>
`nstep = 1; `<br/>
`nu = 22e9; T = 132.7; p = np.array([0.075,0.065]); beamsize = 0.8`<br/>
`Jupiter.ephemeris(tstart,tend,nstep)`<br/>
`Jupiter.casamodel(nu,T,p,beamsize)`<br/>

# Generate a general model 
This functionally generates a model in units of brightness temperature for the given imsize and scalefactor parameters. <br/>
The imsize decides the pixel count of the model, whereas the scalefactor (between 0<x<1) determines the fraction of the planet. The results are stored in <Planet>.genmodel.<br/>  
`nu = 22e9; T = 132.7; p = np.array([0.075,0.065]); imsize = 1000; sfactor = 0.3 `<br/>
`Jupiter.radius = np. array([ 71492.,  66854.,  71492.])`<br/>
`Jupiter.generalmodel(nu,T,p,imsize,sfactor,rotation = False)`<br/>
`Jupiter.plotmodel(Jupiter.genmodel)`<br/>

# Plot the model 
`Jupiter.plotmodel(Jupiter.model)`<br/>

# Produce a cut through the model 
`import matplotlib.pyplot as plt `<br/>
`N = Jupiter.model.shape[0]`<br/>
`plt.plot(Jupiter.model[:,np.int(N/2)],label=('North-South'))`<br/>
`plt.plot(Jupiter.model[np.int(N/2),:],label=('East-West'))`<br/>
`plt.legend()``<br/>
`plt.ylabel('Brightness temperature')``<br/>
`plt.ion()`<br/>
`plt.show()`<br/>

# Export a fits file 
`from astropy.io import fits`<br/>
`hdu_out = fits.PrimaryHDU(Jupiter.model)`<br/>
`outfile = 'output' + '.fits'`<br/>
`hdu_out.writeto(outfile, overwrite=True)`<br/>
`print('Model written to ', outfile)`<br/>
