# Car Image Classification Using CNN

A deep learning image-classification project that classifies car images into three categories: **Audi, Lamborghini, and Mercedes**.

## Project Overview
This project uses a Convolutional Neural Network (CNN) built with TensorFlow/Keras. Images are loaded from training and testing directories, resized to 64×64 pixels, normalized, and augmented before model training.

## Classes
- Audi
- Lamborghini
- Mercedes

## Workflow
1. Load image dataset from class-based directories
2. Rescale image pixel values
3. Apply shear, zoom, and horizontal-flip augmentation to training images
4. Resize images to 64×64
5. Build a CNN with Conv2D and MaxPooling
6. Flatten learned image features
7. Use a 128-unit dense layer
8. Predict three classes with a Softmax output layer
9. Train for 10 epochs and validate on the test set

## Technologies Used
- Python
- TensorFlow
- Keras
- Google Colab

## Model Architecture
- Conv2D: 32 filters, 3×3 kernel, CELU activation
- MaxPooling2D: 2×2 pool
- Flatten
- Dense: 128 units, ReLU activation
- Dense: 3 units, Softmax activation
- Optimizer: Adam
- Loss: Categorical Crossentropy

## Repository Structure
```text
car-image-classification-cnn/
├── dataset/
│   └── test_data/
│       ├── Train/
│       │   ├── audi/
│       │   ├── lamborghini/
│       │   └── mercedes/
│       └── Test/
│           ├── audi/
│           ├── lamborghini/
│           └── mercedes/
├── notebooks/
│   └── Car_Image_Classification_CNN.ipynb
├── report/
├── assets/
├── .gitignore
├── README.md
└── requirements.txt
```

## How to Run
1. Clone the repository.
2. Install dependencies with `pip install -r requirements.txt`.
3. Open the notebook in Google Colab or Jupyter.
4. Update the dataset path to the local `dataset/test_data` folder if needed.
5. Run the notebook cells in order.

## Author
**Parnavi Singh**  
BBA Analytics and Big Data  
UPES, Dehradun
