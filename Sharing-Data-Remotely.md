These are the steps if you want to allow others access to your data. The observer refers to the person that has the data, the user refers to the person wanting accesses. 

1. Login to your NRAO account using your assigned username 'nm'<br/>
    'ssh <nm-observer>@ssh.aoc.nrao.edu'<br/>
	
2. Go to parent directory (one cd ../ from your data directory) <br/>
    'cd ../' <br/>
3. Set the Access license for the user (in the exampleL nm-10117) for all the files in the homedirectory of the observer (in the example nm-2714): <br/>
    'setfacl -m u:nm-<user>:rx <path_to_data>' <br/>
    'setfacl -m u:nm-<user>:rx ~nm-<observer>/*' <br/>
    'setfacl -m u:nm-10117:rx ~nm-2714/*' <br/> 
4. Check if all permission are granted for the user <br/>
    a. The user can ssh in to the lustre machine, and try to access the files in question <br/>
        'cd ~/nm-<observer>'<br/>
        'du -sh' <br/>
    b. In case of permission denied, manually set the file permission using setfacl <br/>
        'setfacl -m u:nm-10117:rx ~nm-2714/<path_to_permission_denied>' <br/> 
4. Open up your machine and your local directory where to copy the files <br/>
5. Copy the files to your local machine <br/>
    'rsync -avzhe ssh --progress <user-name>@<ip-address or server>:<remote path> <local path>'<br/>
    'rsync -avzhe ssh --progress nm-10117@ssh.aoc.nrao.edu:/lustre/aoc/observers/nm-2714/data 2018-Feb-7/'<br/>
