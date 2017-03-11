
## Tensorboard
Start tensorboard (on defualt port:6006):
`tensorboard --logdir=data-science-bowl-2017-data/tensorboard_summaries`   
> Note: this will start tensorboard on the default port:6006. However, only 1 user can listen to this port.   

Start tensorboard on any port (port 8008 for example):    
`tensorboard --logdir=data-science-bowl-2017-data/tensorboard_summaries ---port=8008`  
  



## GPU 
To get tensorflow to not use any GPU:  
`CUDA_VISIBLE_DEVICES="" python model.py`  