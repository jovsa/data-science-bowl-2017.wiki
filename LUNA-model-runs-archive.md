#### Model id: e03f0475-091e-4821-862e-ae5303d670c8 (1489718083)  
Convnet3D 0.1, log loss loss function
> Pre-train validation log loss: 0.98835  
> Post-train validation log loss: 0.25396  
> Total Time usage: 1:19:21  

#### Model id: 3ac0a07d-9264-487a-b730-7c8a04557706 (1490423488)  
Convnet3D 0.1, weighted log loss loss function
> Pre-train validation log loss scikit: 2.0256  
> Pre-train validation accuracy: 0.17483  
> Pre-train validation precision: 0.17483  
> Pre-train validation recall: 0.17483  
> Post-train validation log loss scikit: 1.0672  
> Post-train validation accuracy: 0.6018  
> Post-train validation precision: 0.6018  
> Post-train validation recall: 0.6018  
> Model id: 3ac0a07d-9264-487a-b730-7c8a04557706  
> Total Time usage: 4:56:59  

#### Model id: 2d74f976-3db3-44f0-888e-098fde22fa0c (1490571635)  
Convnet3D 0.1, weighted log loss loss function, per class breakdown of metrics
> Pre-train validation log loss scikit: 2.046  
> Pre-train validation accuracy: 0.13402  
> Pre-train validation precision: 0.13402  
> Pre-train validation recall: 0.13402  
> Post-train validation log loss scikit: 1.0701  
> Post-train validation accuracy: 0.60095   
> Post-train validation precision: 0.60095   
> Post-train validation recall: 0.60095  

#### Model id: 03222e54-efff-49be-af87-03ff4809e75b (1490649714)
Convnet3D 0.2, weighted log loss loss function, stride size 1, 7 classes  
Model not saved as the run as killed prematurely.   
> Pre-train validation log loss scikit: 17.851  
> Pre-train validation accuracy: 0.12142  
> Pre-train validation precision: 0.12142  
> Pre-train validation recall: 0.12142  

#### Model id: 8a055b77-a095-4ffa-8c80-c66430bc009d (1490677167)  
Convnet3D 0.2, weighted log loss loss function, stride size 1, 4 classes
> Pre-train validation log loss scikit: 8.5851  
> Pre-train validation accuracy: 0.32065  
> Pre-train validation precision: 0.32065  
> Pre-train validation recall: 0.32065  
> Post-train validation log loss scikit: 14.496  
> Post-train validation accuracy: 0.58031    
> Post-train validation precision: 0.58031  
> Post-train validation recall: 0.58031  

#### Model id: 9ca33484-231b-475e-812a-71fb6b21fcf7 (1490730549)  
First VGG-16 model, weighted log loss loss function, learning rate 1e-4, 4 classes
> Pre-train validation log loss scikit: 22.419  
> Pre-train validation accuracy: 0.3509  
> Pre-train validation precision: 0.3509  
> Pre-train validation recall: 0.3509  
Ran for a total of 3662/60000 runs as all curves were flat (including weighted log loss)
Looks like network didnt learn anything

#### Model id: 9678da44-245d-4ec3-9e18-55df23f1c7c0 (1490748426)  
VGG-16, weighted log loss loss function  
Using learning rate of 1e-3, 4 classes  
> Pre-train validation log loss scikit: 28.725                                                                                                                                                                  
> Pre-train validation accuracy: 0.16834                                                                                                                                                                        
> Pre-train validation precision: 0.16834                                                                                                                                                                  
> Pre-train validation recall: 0.16834 
ran for a total of 8986/60000 runs as all curves were flat (including weighted log loss)
Looks like network didn't learn anything  

#### Model id: 4a41bdab-8ccc-450c-9fda-7dfa7d8da298 (1490796312)
convnet3D_v0.1 on class = 4 and stride of [1,3,3,3,1]  
> Pre-train validation log loss scikit: 1.4384  
> Pre-train validation accuracy: 0.24743  
> Pre-train validation precision: 0.24743   
> Pre-train validation recall: 0.24743  
> Post-train validation log loss scikit: 0.67751  
> Post-train validation accuracy: 0.74099  
> Post-train validation precision: 0.74099  
> Post-train validation recall: 0.74099  
> Total Time usage: 1:01:49  
  
#### Model id: 851d7a61-2f58-4df7-aad8-eb9d0cfdc46f commit 2d283d71125fa578ddbcff66928ad022237a985  
VGG-16, Removed last 6 convolutional layers, 4 classes, stride size = 1, weighted log loss  
Model killed early | 1371/60000 [1:29:11<62:45:12,  3.85s/it] caused curves flattened out  


#### Model id: cdbd2c2d-cb90-4172-9cb9-f7ca08b82fa8 commit 1a183833dc1338ea25aefdce019a8592296bfc85  
VGG-16, Removed last 6 convolutional layers, 4 classes, stride size = 3, weighted log loss  
> Pre-train validation log loss scikit: 23.832  
> Pre-train validation accuracy: 0.20652  
> Pre-train validation precision: 0.20652  
> Pre-train validation recall: 0.20652  
Model killed early | 21521/60000 [45:21<1:20:43,  7.94it/s] cause curves flattened out

#### Model id: 9e923884-2436-4b41-9b2b-bdf3ead5d220 commit f70876d7ddd4413db48bee4ab32400934e5396ba
VGG-16, Removed last 6 convolutional layers, Removed duplicate convolutional layers from layer 1-3, 4 classes, stride size = 3, weighted log loss  
> Pre-train validation log loss scikit: 26.777  
> Pre-train validation accuracy: 0.18414  
> Pre-train validation precision: 0.18414  
> Pre-train validation recall: 0.18414  

Step 9000                                                                                                                                                                                          
> Validation log loss scikit: 14.488                                                                                                                                                                          
> Validation accuracy: 0.58052                                                                                                                                                                               
> Validation precision: 0.58052                                                                                                                                                                              
> Validation recall: 0.58052  

Note: Model overtrains at 10000 steps. Do not run this model more than 9000 steps.  

#### Model id: 107229bc-3fe7-4bfc-b37f-0c0342c008b8 commit 457ffabbf5089f7ce0988d50cda54a69318d758e 
VGG-16, Removed last 6 convolutional layers, Removed duplicate convolutional layers from layer 1-3, Reduced num_filters by half to 32, 64, 128 in first 3 convolutional layers, 4 classes, stride size = 3, weighted log loss  
> Pre-train validation log loss scikit: 22.214  
> Pre-train validation accuracy: 0.19143  
> Pre-train validation precision: 0.19143  
> Pre-train validation recall: 0.19143  

Step 11000
> Validation log loss scikit: 27.314  
> Validation accuracy: 0.20917  
> Validation precision: 0.20917  
> Validation recall: 0.20917  
Killed model early as curves flattened out | 11965/60000 [21:18<1:09:01, 11.60it/s]

#### Model id: 8289a9f1-6024-462b-9319-e91fb051a376 commit 8a4c0bb231b681183530e4670d5bc38cb42d6379
VGG-16, Removed last 6 convolutional layers, Removed duplicate convolutional layers from layer 1-3, Reduce size of dense layers by half, 4 classes, stride size = 3, weighted log loss  

> Pre-train validation log loss scikit: 22.84  
> Pre-train validation accuracy: 0.19029  
> Pre-train validation precision: 0.19029  
> Pre-train validation recall: 0.19029  

Step 12000
> Validation log loss scikit: 27.314                                                                                                                                                                          
> Validation accuracy: 0.20917                                                                                                                                                                                
> Validation precision: 0.20917                                                                                                                                                                               
> Validation recall: 0.20917
Killed model early as curves flattened out | 12197/60000 [23:25<1:09:51, 11.41it/s]

#### Model id: 6240a8ee-bafd-4089-a351-1f0a43f332fe commit 7d4425d7472868a5b517e1725b093dcce2bb8eb0
VGG-16, Removed last 6 convolutional layers, Removed duplicate convolutional layers from layer 1-3, Add dropout after conv layer3,  4 classes, stride size = 3, weighted log loss  
> Pre-train validation log loss scikit: 21.754  
> Pre-train validation accuracy: 0.33066  
> Pre-train validation precision: 0.33066  
> Pre-train validation recall: 0.33066  

Step 15000
> Validation log loss scikit: 14.488                                                                                                                                                                          
> Validation accuracy: 0.58052                                                                                                                                                                                
> Validation precision: 0.58052                                                                                                                                                                               
> Validation recall: 0.58052 
Killed model early as curves flattened out | 16000/60000 [32:44<1:11:34, 10.25it/s]

#### Model id: fbec47c1-4d2b-443e-9f84-1ecd15f7c9d1 commit 1e1f7db26a58dac15b0d0d42e8e5391220f94701
VGG-16 model matching layers from model id: 4a41bdab-8ccc-450c-9fda-7dfa7d8da298  
> Pre-train validation log loss scikit: 1.4251  
> Pre-train validation accuracy: 0.1865  
> Pre-train validation precision: 0.1865  
> Pre-train validation recall: 0.1865  

Step 45000
> Validation log loss scikit: 0.63134                                                                                                                                                                         
> Validation accuracy: 0.7598                                                                                                                                                                                 
> Validation precision: 0.7598                                                                                                                                                                                
> Validation recall: 0.7598  

Killed early as curves flattened out | 45483/60000 [1:03:08<14:56, 16.19it/s]
Note: This model heavily overfits training data as training log loss is around 0.02 but validation is not

#### Model id: 24816916-551c-4ed1-b05c-f8c55b41cc0f commit ca54ad592178482f06859e94ff78ab4ff2db85ba
3 conv layers num_filters 16, 32, 34
3 dense layers num_outputs 4k, 4k, 1k
stride = 3
filter_size = 3
num_classes = 4
> Pre-train validation log loss scikit: 10.742  
> Pre-train validation accuracy: 0.33696  
> Pre-train validation precision: 0.33696  
> Pre-train validation recall: 0.33696  

Step 10000  
> Validation log loss scikit: 14.488                                                                     
> Validation accuracy: 0.58052                                                                                                                                                                                
> Validation precision: 0.58052                                                                                                                                                                               
> Validation recall: 0.58052  
Killed model early as curves flattened out | 10720/60000 [18:35<1:04:40, 12.70it/s]

#### Model id: 23656c5c-171f-4b9f-9237-9e1468a35728 commit 58e53599fc470872a5504cf4bd6b3fe4e82c91a6  
3 conv layers num_filters 16, 32, 34
2 dense layers num_outputs 512, 128
stride = 3
filter_size = 3
num_classes = 4
L2 regularization = 0.1

> Pre-train validation log loss scikit: 1.4399
> Pre-train validation accuracy: 0.23541
> Pre-train validation precision: 0.23541
> Pre-train validation recall: 0.23541

Step 16000
> Validation log loss scikit: 1.0976                                                                                                                                                                          
> Validation accuracy: 0.58052                                                                                                                                                                                
> Validation precision: 0.58052                                                                                                                                                                               
> Validation recall: 0.58052 

Model killed early as it overfit after 3.5k steps
***

Notes:
* Batch size of 64 is too big to fit into memory.  



