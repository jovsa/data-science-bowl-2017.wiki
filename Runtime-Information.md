## Runtime Commands
### Tensorboard
Start tensorboard (on defualt port 6006):
`tensorboard --logdir=data-science-bowl-2017-data/tensorboard_summaries`   
> Note: this will start tensorboard on the default port:6006. However, only 1 user can listen to this port.   

Start tensorboard on any port (port 8008 for example):    
`tensorboard --logdir=data-science-bowl-2017-data/tensorboard_summaries ---port=8008`  
  
### GPU 
To get tensorflow to use NO GPU:  
`CUDA_VISIBLE_DEVICES="" python model.py`  

Subsequently, to get tensorflow to use 1 GPU:  
`CUDA_VISIBLE_DEVICES="0" python model.py` 
> Note: Don't assume that `CUDA_VISIBLE_DEVICES="0"` uses the zero-th GPU. Tensoflow will use any one available GPU with the above command.   

Subsequently, to get tensorflow to use 2 GPU:  
`CUDA_VISIBLE_DEVICES="0,1" python model.py` 

## Runtimes  
> These times are meant to be used as guidelines of how long it takes to run the following files   

* luna-model.py (total time: 4:56:59)  
* luna-model-predict.py (total time: 11:38:58)     
* luna-model-predict-cancer.py (total time: )  

