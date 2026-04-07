# 😷 Live Face Mask Detection (IILM-GN)

This project is a real-time face mask detection system built using **OpenCV** and **TensorFlow**. It utilizes a pre-trained Keras model (`mask_detection_model.h5`) to classify whether a person is wearing a mask or not based on a live webcam feed.

## 🚀 Features
- **Real-time Detection:** Detects faces and classifies mask usage via a live webcam.
- **Visual Indicators:** Displays a green rectangle and "Mask" label if a person is wearing a mask, or a red rectangle and "No Mask" label if they are not.
- **Easy Integration:** Simple codebase for developers to extend for attendance or monitoring systems.

## 🛠️ Project Structure
- `live_face_mask.py`: Main script for real-time detection via webcam.
- `mask_detection_model.h5`: Pre-trained Keras model (CNN).
- `requirements.txt`: List of dependencies needed to run the project.

## 📋 Prerequisites
Before running the project, ensure you have **Python 3.x** installed on your system.

## 🖥️ How to Run on Another System

### 1. Clone the Repository
```bash
git clone https://github.com/merajalamcs27/Meraj-Alam_CS-2341348_IILM-GN-FaceMask-Detection-.git
cd Meraj-Alam_CS-2341348_IILM-GN-FaceMask-Detection-
```

### 2. Install Dependencies
It is recommended to use a virtual environment. Install required libraries using:
```bash
pip install -r requirements.txt
```

### 3. Run the Application
Start the detection program by running:
```bash
python live_face_mask.py
```

### 4. How it works
- The program opens your webcam.
- It uses the Haar Cascade classifier to detect faces in every frame.
- The detected face is resized and passed to the trained model.
- Press **'q'** to quit the application.

---
**Author:** Meraj Alam (CS-2341348)  
**Location:** IILM Greater Noida