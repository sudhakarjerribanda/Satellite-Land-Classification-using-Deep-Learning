# Satellite-Based Land Classification Using Deep Learning

This project explores how deep learning can be used to automatically classify land-use patterns from satellite imagery. Using convolutional neural networks and transfer learning, the system learns visual patterns in remote sensing data to distinguish between different land cover types.

The project demonstrates an end-to-end computer vision workflow — from model design and training to performance comparison — with a strong focus on real-world remote sensing applications.

---

## Why This Project Matters

Satellite imagery plays a critical role in agriculture monitoring, urban planning, environmental protection, and disaster response. Manual land classification is time-consuming and error-prone. This project shows how deep learning can automate and scale land-use classification with high accuracy.

---

## Project Highlights

- Built a custom CNN model from scratch to learn spatial features from satellite images  
- Applied transfer learning using ResNet to improve performance with limited data  
- Compared model architectures to understand trade-offs in accuracy and training efficiency  
- Demonstrated practical use of deep learning in geospatial and remote sensing domains  

---

## Models Implemented

- **Custom Convolutional Neural Network (CNN)**  
  Designed and trained to extract hierarchical spatial features directly from satellite images.

- **ResNet (Transfer Learning)**  
  Leveraged a pretrained ResNet architecture to improve generalization and convergence speed.

---

## Tools and Technologies

- Python  
- Jupyter Notebook  
- TensorFlow / Keras  
- NumPy, Pandas  
- Matplotlib  

---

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
