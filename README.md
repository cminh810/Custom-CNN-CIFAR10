# ***Custom-CNN***

## **Overview**
- This model is inspired by the convolution block in *VERY DEEP CONVOLUTIONAL NETWORKS FOR LARGE-SCALE IMAGE RECOGNITION* by Karen Simonyan and Andrew Zisserman. 
- The model explores the use of data augmentation and how implementation of it may save the model from overfitting.

## **Model details**

**Features**
1. **Double Convolution Block** 
2. **ReLU** activation
3. **Dropout** to avoid overfitting
4. **One linear hidden layer** before extracting output
5. **Cross entropy loss**

**Dataset**
- Evaluated on **CIFAR-10** (32×32 natural images, 10 classes) imported from `torch_vision.datasets`.

**Augmentation**
- Random horizontal flip
- Random rotation
- Random crop with padding
- Normalization with mean = [0.5,0.5,0.5], std = [0.5,0.5,0.5]

## **Training**

**Setup**
- Python: **3.11**
- PyTorch: **2.5.1+cu121**
- GPU: **RTX 4070 Super**

**Hyperparameters**
- Epochs: **60**
- Learning rate: **0.001**
- Optimizer: **Adam** 
- Scheduler: **LinearLR** with (start_factor = 0.1, end_factor = 1, total_iters = 30)

**Result** of ***Image Classification***
- Top-1 Accuracy = 93.5 % (CIFAR-10), can get higher if trained with more epochs
- Parameters ≈ 6.680M

**Visualization**
*Metrics plotting*
<p align="center">
  <img src="Images/output.png" alt="Training" width="600"/> <br>
  <em> Training loss and accuracy curves </em>
</p>

*Classified outputs on CIFAR-10*
<p align="center">
  <img src="Images/classified.png" alt="Classified ouput" width="600"/> <br>
  <em> Classified predictions </em>
</p>
