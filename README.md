# Face Mask Detection using CNN

## Sample Predictions

### Test Image 1 — Person Wearing Mask

**Input Image**

![Input Mask](notebooks/test.jpg)

**Model Output**

![Output Mask](output_mask_men.png)

---

### Test Image 2 — Person Without Mask

**Input Image**

![Input No Mask](notebooks/test1.jpg)

**Model Output**

![Output No Mask](output_without_mask_men.png)

---

## Project Overview

This project implements a Deep Learning model to detect whether a person is wearing a face mask or not from images. A Convolutional Neural Network (CNN) is trained on labeled face images to perform binary classification.

Face mask detection is a computer vision application that classifies faces into “with mask” and “without mask” categories using deep learning.

---

## Key Features

- Image classification using CNN  
- Detection of Mask and No Mask classes  
- High accuracy on unseen test data  
- Model saving and loading  
- Performance evaluation using confusion matrix and classification report  
- Clean and modular project structure  

---

## Technologies Used

- Python  
- TensorFlow / Keras  
- OpenCV  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## Dataset

The dataset consists of images of people with and without face masks.

**Dataset Source:** Kaggle Face Mask Dataset  

Note: Due to size limitations, the dataset is not included in this repository.

---

## Project Structure

Face-Mask-Detection-CNN/
│
├── data/
├── notebooks/
│ └── training.ipynb
│
├── models/
│ └── mask_model.h5
│
├── app/
│ └── predict.py
│
├── requirements.txt
└── README.md


---

## Model Architecture

The CNN model includes:

- Convolutional layers for feature extraction  
- MaxPooling layers for dimensionality reduction  
- Fully connected Dense layers  
- Dropout layer to prevent overfitting  
- Softmax output layer for classification  

---

## Training Details

- Optimizer: Adam  
- Loss Function: Categorical Crossentropy  
- Evaluation Metric: Accuracy  
- Epochs: 15  
- Batch Size: 32  

---

## Results

**Test Accuracy: ~96%**

The model demonstrates strong performance with balanced precision and recall for both classes.

---

## How to Run

### 1. Clone the Repository

git clone https://github.com/hilalanas20/Face-Mask-Detection-CNN.git


### 2. Navigate to Project Folder

cd Face-Mask-Detection-CNN


### 3. Install Dependencies

pip install -r requirements.txt


### 4. Run the Notebook

Open `notebooks/training.ipynb` and execute all cells.

---

## Future Improvements

- Real-time webcam mask detection  
- Transfer learning using MobileNetV2 or ResNet  
- Deployment as a web application  
- Integration with face detection models  
- Mobile application support  

---

## Author

**Hilal Janas**

GitHub: https://github.com/hilalanas20
