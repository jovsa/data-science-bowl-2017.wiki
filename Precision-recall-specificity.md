How to calculate precision, recall, specificity from confusion matrix (7 classes)

Y_pred_val   [4 4 5 4 4 4 0 4 0 4 5 4 6 1 3 5 4 4 0 1 0 5 5 4 0 5 1 1 4 1 4 0]
Y_labels_val [0 0 0 0 2 0 0 0 0 0 0 2 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 2 3 0 0]

TP(0) = 6
FP(0) = 0
FN(0) = 22

Precision = TP/(TP+FP) = 1
Recall = TP/(TP+FN) = 0.2142
Specificity = TN/(TN + FP) = 

Precision_c = Mii/Sum(j) [Mji] = 6/6 = 1
Recall_c = Mii/Sum(j) [Mij] = 6/(28) = 0.2142
Specificity_c = M[1:7, 1:7] / (M[1:7, 1:7] + M[:, 0] - M[0, 0]) = 4/ (4 + 0) = 1

TN(0) = M[1:7, 1:7] = M[:, :] - (M[0, :] + M[:, 0] - M[0, 0]) = sum_all - (sum_row_0 + sum_col_0 - m[0,0])
FP(0) = M[1:7] = M[:, 0] - M[0, 0] = sum_col_0 - m[0,0]

M =  
          Predicted  
        0  1  2  3  4  5  6   
A   0[[ 6  4  0  1 10  6  1]  
c   1 [ 0  0  0  0  0  0  0]  
t   2 [ 0  0  0  0  3  0  0]  
u   3 [ 0  1  0  0  0  0  0]  
a   4 [ 0  0  0  0  0  0  0]  
l   5 [ 0  0  0  0  0  0  0]  
    6 [ 0  0  0  0  0  0  0]]  