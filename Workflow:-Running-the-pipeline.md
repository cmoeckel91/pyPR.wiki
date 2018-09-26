The CASA pipeline gives you a head start when it comes to flagging and calibrating your data, however, especially for the VLA, you should always go back and clean up both the calibrators and your data. Get used to running the pipeline, since it's very recommended to flag and calibrate everything using the pipeline. 

## The bare minimum
All you need for your Pipeline to run is the ASDM file, as provided by the Archive (that's your large dataset) and the pipeline script in one folder. The pipeline script ([casa_pipescript.py](https://science.nrao.edu/facilities/vla/data-processing/pipeline/CIPL#the-casa-pipescript-py-file)) should look similar to this, where the only thing you need to adjust is the visibility for your `hifv_importadata`:  


*** 
    __rethrow_casa_exceptions = True
    context = h_init()
    context.set_state('ProjectSummary', 'observatory', 'Karl G. Jansky Very Large Array')
    context.set_state('ProjectSummary', 'telescope', 'EVLA')
    try:
        hifv_importdata(ocorr_mode='co', nocopy=False, vis=['17A-036_sb33396577_1_1.57786.30513641203'], createmms='automatic', asis='Receiver CalAtmosphere', overwrite=False)
        hifv_hanning(pipelinemode="automatic")
        hifv_flagdata(intents='*POINTING*,*FOCUS*,*ATMOSPHERE*,*SIDEBAND_RATIO*, *UNKNOWN*, *SYSTEM_CONFIGURATION*, *UNSPECIFIED#UNSPECIFIED*', flagbackup=False, scan=True,     baseband=True, clip=True, autocorr=True, hm_tbuff='1.5int', template=True, online=True, tbuff=0.0, fracspw=0.05, shadow=True, quack=True, edgespw=True)
        hifv_vlasetjy(fluxdensity=-1, scalebychan=True, reffreq='1GHz', spix=0)
        hifv_priorcals(tecmaps=False)
        hifv_testBPdcals(weakbp=False)
        hifv_flagbaddef(pipelinemode="automatic")
        hifv_checkflag(pipelinemode="automatic")
        hifv_semiFinalBPdcals(weakbp=False)
        hifv_checkflag(checkflagmode='semi')
        hifv_semiFinalBPdcals(weakbp=False)
        hifv_solint(pipelinemode="automatic")
        hifv_fluxboot(pipelinemode="automatic")
        hifv_finalcals(weakbp=False)
        hifv_applycals(flagdetailedsum=True, flagbackup=True, calwt=[True], flagsum=True, gainmap=False)
        hifv_targetflag(intents='*CALIBRATE*,*TARGET*')
        hifv_statwt(pipelinemode="automatic")
        hifv_plotsummary(pipelinemode="automatic")
        hif_makeimlist(nchan=-1, calmaxpix=300, intent='PHASE,BANDPASS')
        hif_makeimages(tlimit=2.0, hm_negativethreshold=-999.0, subcontms=False, hm_masking='none', masklimit=4, maxncleans=1, hm_growiterations=-999, cleancontranges=False,     noise='1.0Jy', hm_minbeamfrac=-999.0, target_list={}, robust=-999.0, parallel='automatic', weighting='briggs', hm_noisethreshold=-999.0, hm_lownoisethreshold=-999.0,     npixels=0, hm_sidelobethreshold=-999.0)
    finally:
        h_save()
***
 
## Running the pipeline 
There are two options to run the pipeline. It's probably a good idea to run the pipeline on the NRAO clusters, since you need an excessive amount of computing. 

### Option 1: batch mode (recommended) 
This option runs without scheduling a node, and is not killed if you accidentally exceed your node's capabilities. Option 2 never worked for me, so I resorted to Option 1 instead. 
1. ssh to the [NRAO-cluster](https://science.lbo.us/facilities/vla/docs/manuals/computing-resources/accounts) and then into the `nmpost-master`
2. Navigate to your folder where your ASDM and your pipescript is stored 
3. Create a bash file (batch_pipescript.sh). Change the working directory to where your data are stored, and change the direction where your casa_pipescript.py is found. 

*** 
    #PBS -V                                                 # Export all environment variables from the qsub commands environment to the batch job.
    #PBS -l pmem=36gb,pvmem=46gb                            # Amount of memory needed by each processor (ppn) in the job.
    #PBS -d /lustre/aoc/observers/nm-10117/data/pipeline # Working directory (PBS_O_WORKDIR) set to your Lustre area
    #PBS -m afe     # Send email when Jobs abort, fail or executed well 
    
    xvfb-run -d casa-pipe --nogui -c /lustre/aoc/observers/nm-10117/data/pipeline/casa_pipescript.py
***


### Option 2: interactive cluster 
1. ssh to the [NRAO-cluster](https://science.lbo.us/facilities/vla/docs/manuals/computing-resources/accounts) (Submit a ticket if you don't have an account) 
2. Request a node (should only take a few moments)
*** 
    ssh nmpost-master
    # 14 days, one core 
    nodescheduler --request 14 1 
    # find your nmpost, mine was nmpost014  
    qstat -n1u nm-10117
***
3. ssh into your computing node 
***
    # ssh to post 
    ssh nmpost014
***
4. Navigate to your folder where your ASDM and your pipescript is stored 
5. Start casa in pipemode and run the pipescript 

***
    casa --pipeline 
    #In CASA
    execfile('casa_pipescript.py')
***