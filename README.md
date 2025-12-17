# Satellite-Based Land Classification Using Deep Learning

This project focuses on land cover classification from satellite imagery using deep learning techniques.
It applies Convolutional Neural Networks (CNN) and transfer learning with ResNet to classify satellite images
into different land-use categories. The project demonstrates practical skills in computer vision, deep learning,
and model evaluation.

## Project Overview

- Implemented CNN models from scratch for satellite image classification
- Applied transfer learning using ResNet architecture
- Compared model performance across architectures
- Demonstrated real-world application of deep learning for remote sensing

## Models Used

- Custom Convolutional Neural Network (CNN)
- ResNet (Transfer Learning)

## Tools and Technologies

- Python
- Jupyter Notebook
- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib

## Repository Structure

```
Satellite_Land_Classification_GitHub/
│── notebooks/
│   ├── train_cnn.ipynb
│   ├── train_resnet.ipynb
│── src/
│── data/
│── docs/
│   └── 23MSP3133_PROJECT_2_REPORT.docx
│── README.md
```

## How to Run

1. Install required libraries
   ```
   pip install tensorflow numpy pandas matplotlib
   ```

2. Open Jupyter Notebook
   ```
   jupyter notebook
   ```

3. Run notebooks in the following order
   - train_cnn.ipynb
   - train_resnet.ipynb

## Key Takeaways

- Deep learning models can effectively classify satellite imagery
- Transfer learning improves accuracy with limited training data
- CNN-based approaches are suitable for remote sensing tasks

## Future Improvements

- Add more satellite datasets
- Experiment with EfficientNet and Vision Transformers
- Deploy model as a web application