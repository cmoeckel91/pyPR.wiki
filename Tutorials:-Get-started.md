This tutorial walks you through copying the data to your local machine. 

1. Open terminal 
2. Make a directory called pyPR, and move to the directory. 
3. `git clone https://github.com/cmoeckel91/pyPR.git `

Open up phython (>3.x), ideally ipython. <br/>
`source activate <py3 env>` <br/> 

To get started introduce often used functionalities:<br/> 
`import numpy as np ` <br/>
`import matplotlib.pyplot as plt `<br/>
`import pyPR ` <br/>
`from pyPR import PlanetGeometry `<br/>
`Jupiter = pyPR.PlanetGeometry.Planet('Jupiter')`<br/>
# Generate the model 
`tstart = '2017-02-02 08:24'`<br/>
`tend = '2017-02-02 08:25'`<br/>
`nstep = 1; `<br/>
`nu = 22e9; T = 132.7; p = np.array([0.075,0.065]); beamsize = 0.8`<br/>
`Jupiter.ephemeris(tstart,tend,nstep)`<br/>
`Jupiter.casamodel(nu,T,p,beamsize)`<br/>
# Plot the model 
`Jupiter.plotmodel()`<br/>

