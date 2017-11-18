Sometimes it can be helpful to switch between python versions 2<->3. Follow these points to switch between them. 

1. Install an alternative python environment <br/>
`conda install python=2.7.8` <br/> 
or<br/>
`conda install python=3.6.1` <br/>

2. Create an environment for the old and the new python environment <br/>
`conda create -n py36 python=3.6.1 anaconda`<br/>
`conda create -n py27 python=2.7.8 anaconda` 

3. Change to the new environment<br/>
`source activate py36` 
