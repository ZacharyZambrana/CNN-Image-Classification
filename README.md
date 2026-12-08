# CNN Image Classification Project

Using CIFAR-10 and CNN to create and fine-tune image classifier model. Started with a baseline CNN with 3 2D Convolutional layers and 2 Dense layers. Next tested a more complex model with batch normalization, a dropout layer, and more convolutional layers which saw a 12.9% improvement in validation accuracy from the baseline model. Then did data augmentation to this advanced model and again saw a jump of 3% in validation accuracy. I then tried to create a lighter weight version of the advanced model with only ~20% of the parameters and it performed well at 79.14% validation accuracy VS. the advanced models 83.76%. I decided to use the advanced model in the end to test with and these were the final results of the project:


Final Results:
===================================================================================================
Model:                      Val Accuracy (%)  Test Accuracy (%)    Key Features
- Baseline                  70.859998%        Not tested           Simple CNN     
- Add BatchNorm + Dropout   83.759999%        Not tested           BN + Dropout       
- Add Data Augmentation     87.850559%        Not tested           BN + Dropout + Augmentation       
- Final (Full Train Set)    N/A               86.89%               Best model on full dataset

## Final Results

| Model | Val Accuracy | Test Accuracy | Key Features |
| :--- | :---: | :---: | :--- |
| Baseline | 70.86% | — | Simple CNN |
| Add BatchNorm + Dropout | 83.76% | — | BN + Dropout |
| Add Data Augmentation | 87.85% | — | BN + Dropout + Augmentation |
| **Final (Full Train Set)** | **—** | **86.89%** | **Best model on full dataset** |
