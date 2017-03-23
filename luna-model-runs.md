#### Model id: e03f0475-091e-4821-862e-ae5303d670c8 (1489718083)  
> Pre-train validation log loss: 0.98835  
> Post-train validation log loss: 0.25396  
> Total Time usage: 1:19:21  

#### Model id: 58b7c411-14d8-46ac-9f2d-3f1124bcc28b (1490139095)  
> Possible mistake in _Y labels due to incorrect copying. Ignore this run  

#### Model id: bb8b9e23-c6c8-4f5e-b176-fdda2c25d4bc (1490158120)  
> First model run with weighted_log_loss and segmented input chunks  

#### Model id: 47fcb401-f802-4291-af34-e3af905ca791 (1490212225)  
> First model run with new metrics (precision, recall, sensitivity)  
> Anomalous increased in log_loss, weighted_log_loss at around 25k steps  

#### Model id: 4ac606cc-c995-48d7-a166-da582d67186a (1490217350)  
> Model run with new metrics removed (weighted_log_loss)  

#### Model id: caa963cd-e697-4458-8a6f-66faedb32b01 (1490222219)  
> Model run with code reverted to commit 108a7ee5c4de52312aac8309b2b23b8bba803bf4 (Minimize based on weighted log loss. Train LUNA model on chunks from segmented scans.)  

#### Model id: df592dcc-04ef-4ec5-87c2-5ca4229cd1f4 (1490233056)  
> Model run with commit df359a3af10a6e83ac46ce8aa4823a93bc3bba87 reverted. Also seeded np.random with 42 to generated identical batches.  
> Pre-train validation log loss scikit: 1.9814  
> Pre-train validation accuracy: 0.15912  
> Pre-train validation precision: 0.15912  
> Pre-train validation recall: 0.15912  
>Post-train validation log loss scikit: 4.4756  
>Post-train validation accuracy: 0.87042  
>Post-train validation precision: 0.87042  
>Post-train validation recall: 0.87042  

#### Model id: 189c0de1-2a23-4758-8ffb-f2b9388b59da (1490239148)  
>This model, the optimisation metric is regular log loss.  
>Pre-train validation log loss scikit: 1.9962  
>Pre-train validation accuracy: 0.11794  
>Pre-train validation precision: 0.11794  
>Pre-train validation recall: 0.11794  
>Post-train validation log loss scikit: 34.129  
>Post-train validation accuracy: 0.011859  
>Post-train validation precision: 0.011859  
>Post-train validation recall: 0.011859  

#### Model id: 4fe5ace3-31c7-43f4-afde-8de79ffae135 (1490246631)  
> Model run with Adam optimizer and weighted log loss.  
> Pre-train validation log loss scikit: 2.0433                                                                                                                                      > Pre-train validation accuracy: 0.0953                                                                                                                                          > Pre-train validation precision: 0.0953  
> Pre-train validation recall: 0.0953  
> Post-train validation log loss scikit: 0.56491  
> Post-train validation accuracy: 0.87042  
> Post-train validation precision: 0.87042  
> Post-train validation recall: 0.87042  

#### Model id: 173f94c6-a2a5-49b5-bc94-3de0bbf56ef7 (1490251769)  
>Model run with metrics added back in (precision, recall, specificity)
>Pre-train validation log loss scikit: 2.0876  
>Pre-train validation accuracy: 0.15599  
>Pre-train validation precision: 0.15599  
>Pre-train validation recall: 0.15599  
>Post-train validation log loss scikit: 0.56601  
>Post-train validation accuracy: 0.87042  
>Post-train validation precision: 0.87042  
>Post-train validation recall: 0.87042  