# PCOS Detection using ResNet50 and DenseNet121

Training and testing of two deep learning models that classify ovarian ultrasound images as **Healthy** or **PCOS**. All the code is in the Jupyter notebook in this repository.

> Academic project only. Not for medical diagnosis.

## Method
- Public PCOS ultrasound image dataset from Kaggle
- Images resized to 224 × 224, normalised, and augmented for training
- Transfer learning with frozen ResNet50 and DenseNet121 backbones and a custom classification head
- Trained for 10 epochs on Google Colab

## Results (test set of 1,970 images)
| Metric | ResNet50 | DenseNet121 |
|---|---|---|
| Accuracy | 97.46% | 97.56% |
| PCOS precision | 0.965 | 0.965 |
| PCOS recall | 0.973 | 0.975 |
| Specificity | 0.976 | 0.976 |
| AUC | 0.9762 | 0.9755 |

These results are from one dataset and have not been clinically validated.

## How to run
1. Open the notebook in Google Colab or Jupyter.
2. Download the dataset and update the dataset path in the notebook.
3. Run the cells in order.

## Requirements
Python 3, TensorFlow/Keras, scikit-learn and the other libraries imported in the notebook.

