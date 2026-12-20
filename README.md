# CIFAR-10 Model Comparison: FCNN vs CNN vs ResNet50 vs SIFT + BoVW + SVM
 
A side-by-side comparison of four image classification approaches on CIFAR-10, trained and evaluated on the **same class-balanced sample** with the **same metrics**, so the results are directly comparable.
 
The goal is not just to find the most accurate model, but to understand *why* each one behaves the way it does: underfitting, overfitting, and the cost of accuracy in training time.
 
---
 
## Results
 
| Model | Training time | Train accuracy | Test accuracy |
|---|---|---|---|
| FCNN | 49.7 s | 36.8% | 35.8% |
| CNN (from scratch) | 135.7 s | 97.5% | 57.6% |
| ResNet50 (fine-tuned) | 41.0 min | 98.6% | **86.8%** |
| SIFT + BoVW + SVM | 17.9 s | 99.8% | 24.0% |
 
---
 
## Dataset
 
- **CIFAR-10**: 60,000 RGB images of 32×32 pixels in 10 classes (50k train / 10k test).
- **Why a sample?** Training was done on CPU only (no GPU), so all four models use a class-balanced sample instead of the full dataset:
  - **4,000** training images (400 per class)
  - **1,000** test images (100 per class)
- The same sample is used for every model to keep the comparison fair.
 
---
 
## Models
 
### 1. FCNN (Fully Connected Neural Network)
- Each 32×32×3 image is flattened into a 3,072-value vector.
- Two hidden layers (1024 → 256 units) with ReLU and dropout.
- Trained for 12 epochs with the Adam optimizer.
- No convolution, so spatial structure between pixels is lost before the network sees the image.
 
### 2. CNN (trained from scratch)
- 3 convolutional blocks (32 → 64 → 128 filters), each followed by batch normalization and max-pooling.
- A small dense head (256 units) for the final 10-class prediction.
- Trained for 12 epochs with the Adam optimizer.
 
### 3. ResNet50 (fine-tuned)
- ImageNet-pretrained backbone.
- Images upsampled from 32×32 to 128×128 to suit the architecture.
- Backbone frozen; only the last residual block (`layer4`) and the new classification head are trained.
- Trained for 5 epochs.
 
### 4. SIFT + BoVW + SVM (classical pipeline)
- SIFT descriptors extracted from every training image.
- `MiniBatchKMeans` builds a 150-word visual vocabulary.
- Each image becomes a normalized histogram of visual words (Bag of Visual Words).
- An RBF-kernel SVM classifies the histograms.
- No neural network involved.
 
---
 
## Evaluation
 
Every model is compared on:
 
- Training time
- Train accuracy
- Test accuracy
- Classification report (per-class precision, recall, F1)
- Confusion matrix
 
---
 
## Key Takeaways
 
1. **ResNet50 wins on accuracy, but pays in time.** 86.8% test accuracy thanks to pretrained features, at the cost of ~41 minutes of training versus under 3 minutes for the CNN.
2. **The CNN overfits on small data.** 97.5% train vs 57.6% test. More data, augmentation, or regularization would help close the gap.
3. **The FCNN underfits.** Train and test accuracy are nearly identical (36.8% vs 35.8%). It is not memorizing; it lacks the capacity to extract useful features from flattened pixels.
4. **SIFT + BoVW + SVM overfits the hardest.** 99.8% train collapses to 24.0% test, close to chance. This points to a tuning issue (SVM regularization, vocabulary size), and 32×32 images also give SIFT very few stable keypoints.
 
---
 
## Project Structure
 
```
.
├── <project_TechTrek_cifar10_model_comaparison(2)>.ipynb  # Full experiment: training and evaluation
├── cifar10_comparison_presentation.pptx   # Presentation of the results
└── README.md
```
 
## Future Work
 
- Train on the full 60,000-image dataset (with GPU).
- Add data augmentation and stronger regularization for the CNN.
- Tune the SVM (regularization, kernel parameters) and the visual vocabulary size.
- Fine-tune more ResNet50 layers and compare against the frozen-backbone setup.
 
---
 
## Author
 
**Michel Magdi**
Software Engineering / MLE student, Helwan National University (Cairo, Egypt)
 
