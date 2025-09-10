# Pneumonia Detection with Convolutional Neural Networks

A deep learning project that uses Convolutional Neural Networks (CNNs) to automatically detect pneumonia from chest X-ray images. The model achieves high accuracy in classifying X-rays as either normal or showing signs of pneumonia.

## 🎯 Project Overview

This project implements a CNN-based image classifier to assist in pneumonia diagnosis from chest X-ray images. The model is trained on a labeled dataset of chest X-rays and can distinguish between normal lungs and those affected by pneumonia with 91.5% test accuracy.

## 📊 Model Performance

- **Test Accuracy**: 91.5%
- **Validation Accuracy**: 92.8% (final epoch)
- **Architecture**: 4-layer CNN with dropout regularization
- **Training Time**: 20 epochs

### Classification Report
```
              precision    recall  f1-score   support
   PNEUMONIA       0.89      0.89      0.89       234
      NORMAL       0.93      0.93      0.93       390
    accuracy                           0.92       624
   macro avg       0.91      0.91      0.91       624
weighted avg       0.92      0.92      0.92       624
```

## 🏗️ Model Architecture

The CNN model consists of:
- **4 Convolutional Layers** (32, 64, 128, 256 filters)
- **4 MaxPooling Layers** for dimensionality reduction
- **2 Dense Layers** (512, 128 neurons) with ReLU activation
- **2 Dropout Layers** (0.5, 0.3) for regularization
- **Output Layer** with sigmoid activation for binary classification

## 🛠️ Technologies Used

- **TensorFlow/Keras** - Deep learning framework
- **Python** - Programming language
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization
- **Scikit-learn** - Model evaluation metrics
- **OpenDatasets** - Dataset downloading

## 📁 Dataset

The project uses the [Labeled Chest X-Ray Images dataset](https://www.kaggle.com/datasets/tolgadincer/labeled-chest-xray-images) from Kaggle, which contains:
- **Training Set**: 5,232 images (4,186 train, 1,046 validation after split)
- **Test Set**: 624 images
- **Classes**: Normal and Pneumonia
- **Format**: Grayscale chest X-ray images

## 🔧 Key Features

### Data Preprocessing
- **Normalization**: Pixel values scaled to [0, 1] range
- **Grayscale Conversion**: X-ray images processed as single-channel
- **Automatic Resizing**: Images resized to consistent dimensions

### Data Augmentation
The model uses several augmentation techniques to improve generalization:
- Random horizontal flips
- Small rotations (10%)
- Random zoom (10%)
- Brightness adjustments
- Small translations

### Model Training
- **Optimizer**: Adam
- **Loss Function**: Binary crossentropy
- **Metrics**: Accuracy
- **Epochs**: 20
- **Validation Split**: 20% of training data

## 📈 Training Results

The model shows consistent improvement over 20 epochs:
- Starts with ~72% training accuracy
- Reaches ~94% training accuracy by epoch 20
- Validation accuracy stabilizes around 92-96%
- No significant overfitting observed

## 🎯 Use Cases

This model can be used for:
- **Medical Screening**: Preliminary screening of chest X-rays
- **Educational Purposes**: Learning deep learning for medical imaging
- **Research**: Baseline model for pneumonia detection research
- **Telemedicine**: Remote diagnosis assistance

## 📊 Model Evaluation

The model demonstrates:
- **High Precision**: 93% for normal cases, 89% for pneumonia
- **Balanced Performance**: Good recall for both classes
- **Reliable Classification**: Consistent performance across test set

## 🔮 Future Improvements

Potential enhancements:
- **Transfer Learning**: Use pre-trained models (VGG16, ResNet)
- **Ensemble Methods**: Combine multiple models
- **Advanced Augmentation**: More sophisticated data augmentation
- **Attention Mechanisms**: Highlight important image regions
- **Multi-class Classification**: Detect different types of lung conditions

## 📚 References

- Dataset: [Labeled Chest X-Ray Images](https://www.kaggle.com/datasets/tolgadincer/labeled-chest-xray-images)
- TensorFlow Documentation
- Keras API Reference


**Note**: This project is for educational purposes. Always consult healthcare professionals for medical advice.