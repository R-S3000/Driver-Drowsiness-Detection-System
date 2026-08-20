**Real-Time Driver Drowsiness Alert System**
A lightweight, real-time computer vision system built to mitigate road accidents caused by driver fatigue and microsleep. By tracking 468 3D facial landmarks via MediaPipe Face Mesh, the application calculates the Eye Aspect Ratio (EAR) in real time and triggers multi-threaded audio-visual alerts when sustained eye closure is detected.  
**Key Features & Highlights**
Precision Facial Landmark Tracking: Utilizes MediaPipe Face Mesh to extract 468 3D facial landmarks directly from a live 30 FPS video feed with minimal latency.  
Dynamic EAR Fatigue Detection: Continuously monitors eye behavior using Euclidean distance metrics ($EAR = \frac{d_{vertical}}{d_{horizontal}}$) mapped across designated eye boundary indices ([33, 160, 158, 133, 153, 144] and [362, 385, 387, 263, 373, 380]).  
Temporal Thresholding & Noise Filtering: Enforces an EAR threshold of $< 0.25$ sustained across 20 consecutive frames, preventing false alarms from natural blinking while rapidly flagging microsleep episodes. 
Asynchronous Multi-Threaded Alerting: Implements non-blocking background threading to generate real-time visual UI warnings and a high-frequency audible alarm (1500 Hz beep) without stalling frame inference. 
**Tech Stack**
Languages & Core Libraries: Python, NumPy, SciPy (Euclidean spatial metrics)  
Computer Vision & ML: OpenCV, MediaPipe (Face Mesh solution)  
Concurrency & Output: Python threading, winsound
