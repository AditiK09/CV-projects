## Computer Vision Projects using OpenCV

This repository contains two beginner-to-intermediate computer vision projects built using OpenCV, focusing on classical CV techniques such as object detection, image segmentation, and clustering. These projects helped me build strong foundations before moving to deep learning–based models.

### 🔹 Project 1: Face, Eye & Mouth Detection (Haar Cascades)

Implemented real-time facial feature detection using Haar-like cascade classifiers with webcam input.

##### Highlights:

* Real-time face detection using haarcascade_frontalface_default.xml

* Eye and mouth detection within detected face regions (ROI-based)

* Used grayscale conversion for improved performance

* Tuned parameters (scaleFactor, minNeighbors) to reduce false positives

* Visualized detections using bounding boxes and labels

### ▶️ Usage
- Run the script to start webcam-based detection.
- Press `q` to stop the video stream and exit safely.

##### Key concepts: 
    * Haar-like features
    * object detection
    * ROI
    * Real-time video processing

### 🔹 Project 2: Image Segmentation & Classification

Explored multiple classical image segmentation and clustering techniques.

#### 1️⃣ Thresholding

* Global thresholding

* Adaptive thresholding (Mean & Gaussian)

* Compared performance under uneven lighting conditions

#### 2️⃣ Shape Classification using K-Means

* Unsupervised color-based segmentation

* Grouped shapes into two dominant color clusters

* Demonstrated clustering without labeled data

#### 3️⃣ Coin Segmentation using Watershed Algorithm

* Segmented overlapping coins using marker-based watershed

* Applied distance transform and noise removal

* Labeled individual coins after successful separation

##### Key concepts: Image segmentation, clustering, watershed algorithm

### 🧠 What I Learned

* Classical object detection vs segmentation approaches

* Strengths and limitations of Haar cascades

* How unsupervised learning applies to image processing

* Why CNN-based methods are preferred for complex CV tasks

## 🛠 Tech Stack


### Languages & Tools
- Python  
- OpenCV  
- Visual Studio Code  

### Libraries
- NumPy  
- Matplotlib (matplotlib.pyplot)  

