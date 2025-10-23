🦠 Malaria Cell Image Classification using CNN (LeNet)

This project uses a Convolutional Neural Network (CNN) built with TensorFlow and Keras to automatically classify malaria-infected and uninfected blood cell images from the Malaria dataset available in TensorFlow Datasets (TFDS).

📘 Overview

Malaria is a life-threatening disease caused by parasites transmitted through mosquito bites. Early detection plays a vital role in effective treatment.
This model automates the process of malaria detection using a CNN architecture (inspired by LeNet) that learns directly from blood smear images.

🧩 Key Features

📦 Loads the Malaria dataset directly via tensorflow_datasets

🧹 Automatically splits data into train, validation, and test sets

🖼 Performs image resizing and normalization for consistent input shape (224, 224, 3)

🧠 Uses a LeNet-style CNN with Conv2D, BatchNormalization, and MaxPooling layers

⚙️ Trained using Binary Crossentropy Loss and Adam optimizer

📊 Includes loss and accuracy visualization for both training and validation

🔍 Final evaluation and prediction visualization for infected vs. uninfected cells

🏗️ Model Architecture
Input: (224, 224, 3)
│
├── Conv2D(6, kernel_size=3, activation='relu')
├── BatchNormalization
├── MaxPooling2D
│
├── Conv2D(16, kernel_size=5, activation='sigmoid')
├── BatchNormalization
├── MaxPooling2D
│
├── Flatten
├── Dense(100, activation='relu')
├── Dense(10, activation='relu')
└── Dense(1, activation='sigmoid')

⚙️ Training Configuration

Optimizer: Adam (learning_rate=0.01)

Loss Function: Binary Crossentropy

Metrics: Accuracy

Epochs: 5–10

Batch Size: 32

📊 Results Visualization

The training process plots:

📈 Loss vs. Epochs for both training and validation
<img width="748" height="571" alt="image" src="https://github.com/user-attachments/assets/30bc8738-406a-4bdf-8061-250c8cf30806" />


📈 Accuracy vs. Epochs for both training and validation

<img width="723" height="568" alt="image" src="https://github.com/user-attachments/assets/e07dfac7-f335-4560-8491-f838be94ec17" />


🧪 Evaluation

After training, the model is evaluated on the test set, and predictions are visualized:

Shows original image

Displays predicted vs. actual label:

p → Parasitized

u → Uninfected

🧠 Dependencies
tensorflow
tensorflow-datasets
numpy
matplotlib

🚀 Usage

Clone this repository

git clone https://github.com/Harsh741334/malaria-detection-cnn.git
cd malaria-detection-cnn


Run the script

python malaria detection model.py


The model will automatically:

Download and preprocess the dataset

Train and validate the CNN

Show accuracy and prediction plots

📂 Dataset

Source: TensorFlow Datasets – Malaria

27,558 images of blood smear cells

Two categories:

Parasitized

Uninfected

🏁 Future Improvements

Add data augmentation for improved generalization

Experiment with deeper CNN architectures (VGG16, ResNet50)

Deploy as a web app using Streamlit or Flask

👨‍💻 Author

Harsh Agarwal
📧 Harsh741334@gmail.com
🧠 Student | Machine Learning Enthusiast | Python Developer
