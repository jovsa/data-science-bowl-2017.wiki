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

### Run 10:
NUM_BINS_3 = 50   
NUM_BINS_2 = 50  
NUM_BINS_1 = 50     
NUM_BINS_0 = 50  
TRESHOLD_3 = 0.70  
TRESHOLD_2 = 0.70  
TRESHOLD_1 = 0.70  
TRESHOLD_0 = 0.70   
validation_0-logloss: 0.693147    
Post-trian validation log loss: 0.6931471824645996                   
Generated submission file: - 
commit: 8365808  
Note: Changed source to segmented data.  


### Run 11:
NUM_BINS_3 = 10   
NUM_BINS_2 = 10  
NUM_BINS_1 = 10     
NUM_BINS_0 = 10  
TRESHOLD_3 = 0.90  
TRESHOLD_2 = 0.70  
TRESHOLD_1 = 0.70  
TRESHOLD_0 = 0.70   
validation_0-logloss: 0.575193 
Post-trian validation log loss: 0.5751971660447972       
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491367413.csv
commit: f443628  
Note: Changed source to segmented data.  


### Run 12:
NUM_BINS_3 = 10   
NUM_BINS_2 = 10  
NUM_BINS_1 = 10     
NUM_BINS_0 = 10  
TRESHOLD_3 = 0.50  
TRESHOLD_2 = 0.50  
TRESHOLD_1 = 0.50  
TRESHOLD_0 = 0.50
validation_0-logloss:0.576568 
Post-trian validation log loss: 0.5765678516988243       
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491368064.csv      
commit: 6fa9e9f  
Note: Changed source to un segmented data. 

### Run 13:
NUM_BINS_3 = 300   
NUM_BINS_2 = 300  
NUM_BINS_1 = 300     
NUM_BINS_0 = 300  
TRESHOLD_3 = 0.50  
TRESHOLD_2 = 0.50  
TRESHOLD_1 = 0.50  
TRESHOLD_0 = 0.50
validation_0-logloss:0.574568   
Post-trian validation log loss: 0.5745841370629413          
commit: 8775199  
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491368974.csv    
Note: Changed source to un segmented data. 

### Run 14:
NUM_BINS_3 = 10   
NUM_BINS_2 = 10  
NUM_BINS_1 = 10     
NUM_BINS_0 = 10  
TRESHOLD_3 = 0.20  
TRESHOLD_2 = 0.20  
TRESHOLD_1 = 0.20  
TRESHOLD_0 = 0.20
validation_0-logloss:0.574655   
Post-trian validation log loss: 0.5746984792074987 
commit: f69500a    
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491369849.csv   
Note: Changed source to un segmented data.   


### Run 15:
NUM_BINS_3 = 100   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100     
NUM_BINS_0 = 10 0 
TRESHOLD_3 = 0.00  
TRESHOLD_2 = 0.00  
TRESHOLD_1 = 0.00  
TRESHOLD_0 = 0.00
validation_0-logloss:0.573951  
Post-trian validation log loss: 0.5739569109997579                            
commit: 767340a    
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491373452.csv   
Note: Changed source to un segmented data.     



### Run 16:
NUM_BINS_3 = 10000   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100     
NUM_BINS_0 = 100 
TRESHOLD_3 = 0.00  
TRESHOLD_2 = 0.00  
TRESHOLD_1 = 0.00  
TRESHOLD_0 = 0.00
validation_0-logloss:0.573951  
Post-trian validation log loss: 0.5739569109997579                         
commit: 8306a78    
Generated submission file:  
Note: Changed source to un segmented data.
ERROR: MEMORY ERROR  

### Run 17:
NUM_BINS_3 = 1000   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100     
NUM_BINS_0 = 100 
TRESHOLD_3 = 0.00  
TRESHOLD_2 = 0.00  
TRESHOLD_1 = 0.00  
TRESHOLD_0 = 0.00
validation_0-logloss:0.573951  
Post-trian validation log loss: 0.5739569109997579                            
commit: 8ccf3b2    
Generated submission file:  
Note: Changed source to un segmented data.


### Run 18:
NUM_BINS_3 = 100   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100     
NUM_BINS_0 = 100 
TRESHOLD_3 = 0.28  
TRESHOLD_2 = 0.34  
TRESHOLD_1 = 0.33  
TRESHOLD_0 = 0.08  
validation_0-logloss:0.573725        
Post-trian validation log loss: 0.5737636757748468                       
commit: f2b7192    
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491518684.csv      
Note: Changed source to un segmented data.


### Run 19:
NUM_BINS_3 = 100   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100     
NUM_BINS_0 = 100 
TRESHOLD_3 = 0.73  
TRESHOLD_2 = 0.66  
TRESHOLD_1 = 0.67  
TRESHOLD_0 = 0.92  
validation_0-logloss:0.575597 
Post-trian validation log loss: 0.5756124058472258             
commit: 1134311    
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491519665.csv
Note: Changed source to un segmented data.

### Run 20:
NUM_BINS_3 = 100   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100     
NUM_BINS_0 = 100 
TRESHOLD_3 = 0.04  
TRESHOLD_2 = 0.11  
TRESHOLD_1 = 0.16  
TRESHOLD_0 = 0.12  
validation_0-logloss: 0.573 
Post-trian validation log loss: 0.573             
commit: c1e4fda      
Generated submission file:  
Note: Changed source to un segmented data.


### Run 21:
NUM_BINS_3 = 100   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100     
NUM_BINS_0 = 100 
TRESHOLD_3 = 0.00
TRESHOLD_2 = 0.00 
TRESHOLD_1 = 0.00  
TRESHOLD_0 = 0.00  
validation_0-logloss:0.577679   
Post-trian validation log loss: 0.5776843854891403                   
commit: 512e617      
Generated submission file:   -  
Note: Changed source to un segmented data and used max instead of average. 

### Run 22:
NUM_BINS_3 = 100   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100     
NUM_BINS_0 = 100 
TRESHOLD_3 = 0.00
TRESHOLD_2 = 0.00 
TRESHOLD_1 = 0.00  
TRESHOLD_0 = 0.00  
validation_0-logloss:0.57174  
Post-trian validation log loss: 0.5717398784522499                    
commit: 4786f43        
Generated submission file: /kaggle/dev/data-science-bowl-2017-data/submissions/submission-1491584235.csv 
Note: Changed source to un segmented data and used average and removed sorting. 


### Run 23:
NUM_BINS_3 = 100   
NUM_BINS_2 = 100  
NUM_BINS_1 = 100     
NUM_BINS_0 = 100 
TRESHOLD_3 = 0.00
TRESHOLD_2 = 0.00 
TRESHOLD_1 = 0.00  
TRESHOLD_0 = 0.00  
 validation_0-logloss:0.579892 
Post-trian validation log loss:    
commit: 6b36c63        
Generated submission file:  
Note: Sending random normal values


### Run 23:
validation_0-logloss:0.579892 
Post-trian validation log loss:    
commit: 4fb3ead        
Generated submission file:  
Note: Sending random normal values



