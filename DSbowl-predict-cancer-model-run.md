### Model id: af17a8fc-0338-4582-aa38-acde41585b5d
(commit:ad34bc0b0e625544e48bc77e9d404ff044c8a25b)  
* Optimized using the weighted log loss.  
* Model killed prematurely (7290/60000) as validation curves were flat.  


### Model id: 8db47e57-62c6-470d-92c9-0035b32943b1
(c7206ebf978345086ca8eac28af287d9784aee12)  
* Optimized using softmax_cross_entrophy
* Model killed prematurely (21428/60000) as validation curves ossolating up and down.  



***
## XGBOOST
### Run 1:
NUM_BINS_3 = 10  
NUM_BINS_2 = 10  
NUM_BINS_1 = 10  
NUM_BINS_0 = 10  
validation_0-logloss:0.58225  
Post-trian validation log loss: 0.5838319561311177   
Output file: - (error out)


### Run 2:
NUM_BINS_3 = 1000   
NUM_BINS_2 = 1000  
NUM_BINS_1 = 1000   
NUM_BINS_0 = 1000
validation_0-logloss:0.573762                   
Post-trian validation log loss: 0.5753914003925664    
  


### Run 3:
NUM_BINS_3 = 100   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100   
NUM_BINS_0 = 1000
validation_0-logloss:0.591872                  
Post-trian validation log loss: 0.5928139481161322                             
 


### Run 4:
NUM_BINS_3 = 20   
NUM_BINS_2 = 20  
NUM_BINS_1 = 20     
NUM_BINS_0 = 20  
validation_0-logloss:0.576455                   
Post-trian validation log loss: 0.5764571995607444              


### Run 5:
NUM_BINS_3 = 20   
NUM_BINS_2 = 20  
NUM_BINS_1 = 20     
NUM_BINS_0 = 20  
validation_0-logloss:                   
Post-trian validation log loss:   
Added treshold of 0.6              


### Run 6:
NUM_BINS_3 = 20   
NUM_BINS_2 = 20  
NUM_BINS_1 = 20     
NUM_BINS_0 = 20  
TRESHOLD_3 = 0.97  
TRESHOLD_2 = 0.70  
TRESHOLD_1 = 0.70  
TRESHOLD_0 = 0.70   
validation_0-logloss:0.571444          
Post-trian validation log loss: 0.5714552550443581   
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491335823.csv  


### Run 7:
NUM_BINS_3 = 20   
NUM_BINS_2 = 20  
NUM_BINS_1 = 20     
NUM_BINS_0 = 20  
TRESHOLD_3 = 0.97  
TRESHOLD_2 = 0.70  
TRESHOLD_1 = 0.70  
TRESHOLD_0 = 0.70   
validation_0-logloss:0.581187             
Post-trian validation log loss: 0.5811903851905039
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491359385.csv
commit: 3aaf676  
Note: Changed source to unsegmented data.  


### Run 8:
NUM_BINS_3 = 10   
NUM_BINS_2 = 10  
NUM_BINS_1 = 10     
NUM_BINS_0 = 10  
TRESHOLD_3 = 0.97  
TRESHOLD_2 = 0.70  
TRESHOLD_1 = 0.70  
TRESHOLD_0 = 0.70   
 validation_0-logloss:0.57237                   
Post-trian validation log loss: 0.5723744138010911 
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491360224.csv        
commit: f590524  
Note: Changed source to unsegmented data.  


### Run 9:
NUM_BINS_3 = 10   
NUM_BINS_2 = 10  
NUM_BINS_1 = 10     
NUM_BINS_0 = 10  
TRESHOLD_3 = 0.97  
TRESHOLD_2 = 0.70  
TRESHOLD_1 = 0.70  
TRESHOLD_0 = 0.70   
validation_0-logloss:0.693147    
Post-trian validation log loss: 0.6931471824645996                    
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491361075.csv 
commit: 9b0d0a7  
Note: Changed source to unsegmented data.  



