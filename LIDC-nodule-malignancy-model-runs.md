**c54b3278-d980-449b-af50-cd4634b6f6b5**  
Loss fn: Weighted softmax cross entropy  
Input: Nodules NZ  
Batch size: 32  
Result: Val accuracy maxd out at 40% (loss increasing)  

**4a1eb5ad-57b3-4362-b6f5-1a2c3a6220b4**  
Loss fn: Log loss  
Input: Nodules NZ  
Batch size: 32  
Result: Val accuracy maxd out at 40% (loss increasing)  

**66c76b4a-f718-4b57-bd76-fb6da68da2fd**  
Loss fn: Log loss  
Input: Nodules NZ  
Batch size: 64  
Result: Val log loss increasing very quickly  

**8079c9aa-d8ea-42eb-a227-c243617630fe**  
Loss fn: Log loss  
Input: Nodules NZ augmented  
Batch size: 64  
Result: Both validation and training log loss stuck at 0.34-0.36. May need to increase layers to improve training  

**444f2b22-8509-41a1-838c-216d29db60bf**  
Loss fn: Log loss  
Input: Nodules NZ augmented  
Batch size: 64  
Dropout: 0.5  
Result: Both val and train log loss flat. Model not learning anything  

**45041970-042c-49f5-8a9c-17bf970940fd**  
Loss fn: Log loss  
Input: Nodules NZ augmented  
Batch size: 64  
Dropout: 0.25  
Result: Same perf as previous model since dropout 0.25 implies keep only 25% of previous layers  

**5ec02db1-a571-4153-9094-4ff6d9dfdc5c**  
Loss fn: Log loss  
Input: Nodules NZ augmented  
Batch size: 64  
Dropout: 0.75  
Result: Perf same as 8079c9aa-d8ea-42eb-a227-c243617630fe. Dropout didnt make any difference  

**c19745ba-230d-4b19-b7f0-ad4ffc7cda22**  
Loss fn: Log loss  
Input: Nodules NZ augmented  
Batch size: 64    
Layers: Double number of filters in all convolution layers except first
Result: Val loss start increasing as train loss decreasing (overfitting)  
