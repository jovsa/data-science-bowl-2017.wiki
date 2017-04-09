#### Model id: 9067c9d5-5247-4f9c-8fe7-760a14435c0a
Loss fn: weighted_log_loss  
class weights : 1000/freq

#### Model id: dc477d82-f6db-4971-a1bb-ffb0a8b7fd37
Loss fn: weighted_log_loss  
class weights: freq/sum(freq)

#### Model id: 58049def-43ac-4857-b75a-9e956f0e5f7c
Loss fn: weighted_log_loss  
class weights: sum(freq)/freq [69920.0/40591.0, 69920.0/14624.0, 69920.0/10490.0, 69920.0/4215.0]

#### Model id: fe41dc8d-0881-4c45-ab6f-fa16a807b118  
Loss fn: softmax_cross_entropy instead of weighted_log_loss  
> Model performs well in terms of accuracy, precision, recall, specificity  
> Log loss really high  
> Converged after about 50k steps

#### Model id: 09dc3a07-fbeb-4c86-8f79-39cddccdd84c
Same model as previous run, mistake

#### Model id: 0c37cda6-779a-4bfd-8c7f-253ff3fbe1d8
Loss fn: weighted_softmax_cross_entropy  
W is one of [69920.0/40591.0, 69920.0/14624.0, 69920.0/10490.0, 69920.0/4215.0] based on y_label for that example   
> Performance vs prev model:  
> weighted_cross_entropy - slightly better  
> accuracy - slightly worse  
> recall - higher for classes 2-3 and lower for class 0  
> precision - same  
> specificity - same  

#### Model id: 326d83e6-c870-4639-812c-e64857ca0286
Loss fn: sparse_softmax_cross_entropy  
> Performance vs prev model:  
> weighted_cross_entropy - same as model trained on softmax_cross_entropy   
> accuracy - same as model trained on softmax_cross_entropy
> recall - same as model trained on softmax_cross_entropy
> precision - same as model trained on softmax_cross_entropy  
> specificity - same as model trained on softmax_cross_entropy  

#### Model id: 52ce7abc-89ee-451e-87ee-0371325042ee
Loss fn: weighted_sparse_softmax_cross_entropy  
W is one of [69920.0/40591.0, 69920.0/14624.0, 69920.0/10490.0, 69920.0/4215.0] based on y_label for that example  
> Performance vs prev model:  
> weighted_cross_entropy -    
> accuracy - 
> recall - 
> precision -   
> specificity -     

#### Model id: e03ee7b7-7773-4435-b744-5ea8beb225cf (commit ce10c65de6bc5d93cf8327721429aa53f7ee9cb5)  
Loss fn: softmax_cross_entropy  
> Performance vs prev model:  
> softmax_cross_entropy - flattened out at 0.93
> accuracy - max'd out at 0.6  
> recall - low for classes 1-3  
> precision - low for all classes  
> specificity - low for class 0  

#### Model id: 6bb8bb05-20f1-456c-937b-41c2b7b8d449 (commit b0c32fc06eccd57fa4d47688fa441754c62228ed)  
Loss fn: softmax_cross_entropy  
> Performance vs prev model:  
> softmax_cross_entropy - same as 09dc3a07-fbeb-4c86-8f79-39cddccdd84c
> accuracy - same as 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  
> recall - slightly better for class 2,3 compared to 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  
> precision -  same as 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  
> specificity - same as 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  

#### Model id: 16e4ebd9-ec7c-4fd3-bb79-86c3323fb993 (commit 68c02647b2aea160d986d847c3a406adf39d94d8)  
Loss fn: weighted_softmax_cross_entropy  
W is one of [69920.0/40591.0, 69920.0/14624.0, 69920.0/10490.0, 69920.0/4215.0] based on y_label for that example  
> Performance vs prev model:  
> softmax_cross_entropy - worse than 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  
> accuracy - worse than 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  
> recall -  worse for class 0, 1, 2. better for class 3
> precision - worse than 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  
> specificity - worse than 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  

#### Model id: a69cc80e-4c2c-4200-aac4-4649b1cbab06 (commit 28e3a48a70cdaa0ebc303328dcbe541eb1480673)  
Loss fn: weighted_softmax_cross_entropy
W is one of [69920.0/40591.0, 1.5 * 69920.0/14624.0, 1.5 * 69920.0/10490.0, 69920.0/4215.0] based on y_label for that example  
> Performance vs prev model:  
> softmax_cross_entropy -  same as 09dc3a07-fbeb-4c86-8f79-39cddccdd84c
> accuracy - worse than 6873e6ae-3c8f-442a-a067-e662fefe4fb3    
> recall - higher for class 1, 2, 3. much worse for class 0
> precision - same as 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  
> specificity - slightly better for class 0. worse for class 1. same for class 2, 3  
Analysis: Extra weight penalty for class 1 and 2 improved recall for those classes but made it much worse for class 0. Accuracy worse overall.

#### Model id: 6873e6ae-3c8f-442a-a067-e662fefe4fb3 (commit 080065f8395718a2be42582b45283b4ad1641660)  
Loss fn: softamx_cross_entropy  
Batch size: 128  
> Performance vs prev model:  
> softmax_cross_entropy - same as 09dc3a07-fbeb-4c86-8f79-39cddccdd84c  
> accuracy - slightly better than 09dc3a07-fbeb-4c86-8f79-39cddccdd84c    
> recall - same or better than 09dc3a07-fbeb-4c86-8f79-39cddccdd84c for all classes  
> precision - same for class 0, better for class 1-3  
> specificity - same for class 1-3, better for class 0  
Analysis: Increasing batch size seems to have improved all metrics, looks like this is the new best model.  

#### Model id: 4ba9ca74-7994-42bf-9d9f-3a8dd682e623 (commit b34d4a6e6181ec4f3c100e30814cf41b80999e84)  
Loss fn: softamx_cross_entropy  
Batch size: 128  
Num classes: 2
> Performance vs prev model:  
> softmax_cross_entropy -   
> accuracy - 90%  
> recall - 90+% for both classes  
> precision - 90+% for both classes  
> specificity - 90+% for both classes  
Analysis: Best model yet