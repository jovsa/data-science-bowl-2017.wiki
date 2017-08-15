## SSH Tunnel 
* ml-box-gpu  
`ssh plexadmin@ml-box-gpu.eastus.cloudapp.azure.com`  
_alternatively, to connect to a port_  
 * `ssh -L 8888:localhost:8888 plexadmin@ml-box-gpu.eastus.cloudapp.azure.com`  
 * `ssh -L 8889:localhost:8889 -L 8890:localhost:8890 -L 6006:localhost:6006  plexadmin@ml-box-gpu.eastus.cloudapp.azure.com`   

* ml-box (depreciated as of Feb 1, 2017)   
`ssh -L 8888:localhost:8888 plexadmin@ml-box.canadaeast.cloudapp.azure.com`


## SSH File Sync   
* Ashish computer:   
  * Mounting:  
`sudo sshfs -o allow_other,default_permissions plexadmin@ml-box.canadaeast.cloudapp.azure.com:/kaggle/dev/ashish /mnt/kaggle/dev/ashish`  
  * Unmounting:  
`sudo umount -f /mnt/kaggle/dev/ashish`

* Jovan computer: 
  * Mounting:  
`sudo sshfs -o allow_other,default_permissions,IdentityFile=~/.ssh/id_rsa plexadmin@ml-box-gpu.eastus.cloudapp.azure.com:/kaggle/dev/jovan/ ~/sshfs/`  

`sshfs -o allow_other,default_permissions,reconnect,IdentityFile=~/.ssh/id_rsa plexadmin@ml-box-gpu.eastus.cloudapp.azure.com:/kaggle/dev/jovan ~/sshfs`
  * Unmounting:  
`sudo diskutil unmount ~/sshfs/`   

* Other commands:
 * Grand access to mounted folder:    
`chmod a+rwx ~/sshfs/`
 
* Resources to set up SSH file sync:  
 * [For Mac-OS](https://amaral.northwestern.edu/resources/guides/mounting-remote-folder-os-x-over-ssh)   

## RSync
`rsync -P -e scp ~/GitHub/evolution-strategies-exploration/run_summaries/runtime_analysis.zip plexadmin@ml-box-gpu.eastus.cloudapp.azure.com:/kaggle/dev/jovan/evolution-strategies-exploration/run_summaries/`



## Mount VHD to VM    
https://convective.wordpress.com/2014/05/27/disk-storage-on-linux-vms-in-azure/    
`fdisk -l`   
`mkfs -t ext4 -m 1 /dev/sdc1`  <-- DONT run if VHD already exists

`mkdir /mnt/data`   <-- DONT run if VHD already exists

`sudo mount -t ext4 /dev/sdc1 /kaggle`

`sudo mount -t ext4 /dev/sdd /kaggle_2`

`sudo mount -t ext4 /dev/sdb1 /kaggle_3`   

`lsblk ‒‒fs`  

## Tensorboard
Start tensorboard (on defualt port 6006):
`tensorboard --logdir=data-science-bowl-2017-data/tensorboard_summaries`   
> Note: this will start tensorboard on the default port:6006. However, only 1 user can listen to this port.   

Start tensorboard on any port (port 8008 for example):    
`tensorboard --logdir=data-science-bowl-2017-data/tensorboard_summaries ---port=8008`  
  
## GPU 
To get tensorflow to use NO GPU:  
`CUDA_VISIBLE_DEVICES="" python model.py`  

Subsequently, to get tensorflow to use 1 GPU:  
`CUDA_VISIBLE_DEVICES="0" python model.py` 
> Note: Don't assume that `CUDA_VISIBLE_DEVICES="0"` uses the zero-th GPU. Tensoflow will use any one available GPU with the above command.   

Subsequently, to get tensorflow to use 2 GPU:  
`CUDA_VISIBLE_DEVICES="0,1" python model.py` 