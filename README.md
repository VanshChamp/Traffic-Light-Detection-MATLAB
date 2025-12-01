# Traffic-Light-Detection-MATLAB

## Description
A MATLAB-based comparative study of three traffic light detection methods: a manual GUI tool, an automated adaptive detector, and a simple HSV-based approach. The project evaluates robustness, accuracy, and the importance of contextual awareness for reliable detection.

---

## Overview of Methods

### 1. Interactive GUI-Based Detector
- Manual parameter tuning  
- Housing isolation + Circular Hough Transform  
- RGB + HSV color classification  

### 2. Automated Adaptive Detector
- Fully automatic and context-aware  
- Adaptive radius calculation  
- Two-pass detection (clear + noisy images)  
- High robustness with fewer false positives  

### 3. Simplified HSV-Based Detector
- Global HSV thresholding  
- Blob analysis without housing detection  
- Fast but prone to false positives (e.g., brake lights)

---

## Comparison Table

| Feature        | GUI (App. 1) | Adaptive (App. 2) | HSV (App. 3) |
|---------------|--------------|--------------------|--------------|
| Automation    | Manual       | Automatic          | Automatic    |
| Accuracy      | Very High    | High               | Low–Moderate |
| Robustness    | High         | High               | Low          |
| Strategy      | Shape-first  | Contextual         | Color-first  |
| Weakness      | No autonomy  | Housing failures   | False positives |

---

## Summary
The study highlights that contextual, shape-first processing significantly improves traffic light detection reliability. The adaptive detector offers the best balance of accuracy and automation, outperforming simple color-based methods.
