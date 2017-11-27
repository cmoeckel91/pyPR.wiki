This tutorial gives an overview on how to use some basic functionalities

Open up terminal, activate your phtyon 3 environment (>3.x) <br/>
`source activate <py3x env>` <br/> 

Open python/Ipython ideally <br/>
`ipython`

To get started introduce often used functionalities:<br/> 
`import numpy as np ` <br/>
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
`tstart = '2017-02-02 08:24'`<br/>
`tend = '2017-02-02 08:25'`<br/>
`nstep = 1; `<br/>
`nu = 22e9; T = 132.7; p = np.array([0.075,0.065]); beamsize = 0.8`<br/>
`Jupiter.ephemeris(tstart,tend,nstep)`<br/>
`Jupiter.casamodel(nu,T,p,beamsize)`<br/>

# Plot the model 
`Jupiter.plotmodel(Jupiter.model)`<br/>

# Produce a cut through the model 
`import matplotlib.pyplot as plt `<br/>
`N = Jupiter.model.shape[0]`<br/>
`plt.plot(Jupiter.model[:,np.int(N/2)])`<br/>
`plt.ion()`
`plt.show()`


