# ROADVISION
### Pothole Segmentation Using Digital Image Processing

**ROADVISION** is a computer vision project focused on pothole segmentation using classical digital image processing techniques. This project explores and compares three image segmentation approaches to identify pothole regions from road surface images extracted from video data.

The project was developed as an academic final examination project for the Digital Image Processing course and as a computer vision portfolio project.

---

## 1. Project Overview

Road surface damage, particularly potholes, can affect road safety, driving comfort, and urban infrastructure quality. Identifying potholes through visual inspection can be time-consuming, especially when road conditions need to be monitored across multiple locations.

ROADVISION explores the application of classical image processing techniques to segment pothole regions automatically.

Rather than using deep learning models, this project implements and evaluates thresholding and morphological operations using Python and OpenCV.

## 2. Project Objectives

The main objectives are:

- Implement image preprocessing techniques for road surface images.
- Explore global and adaptive thresholding methods for pothole segmentation.
- Investigate morphological Black-Hat transformation to enhance dark structures.
- Compare segmentation performance using quantitative evaluation metrics.
- Identify the most effective approach among the tested methods.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| OpenCV | Image processing |
| NumPy | Numerical operations |
| Pandas | Data processing and evaluation |
| Matplotlib | Image visualization |
| Scikit-learn | Supporting evaluation utilities |

## 4. Dataset

The project uses a pothole video dataset containing RGB video frames and corresponding ground truth masks.

The dataset is organized into three splits:

- Training
- Validation
- Testing

For this experiment, one frame (frame index 24) was extracted from each video for evaluation.

**Evaluation data:**
- Validation: 124 video samples
- Testing: 123 video samples

The original dataset is not included in this repository. Users must obtain the dataset separately and organize it according to the directory structure expected by the notebook.

## 5. Methodology

The ROADVISION workflow consists of image preprocessing, segmentation, and quantitative evaluation.

### 5.1 Image Preprocessing

The preprocessing stage includes:

1. Frame extraction from video.
2. RGB to grayscale conversion.
3. Median filtering using a 5×5 kernel to reduce image noise.

### 5.2 Segmentation Methods

Three approaches are implemented and compared.

**Method 1 — Median Filter + Global Otsu Thresholding**

- Applies Median Filter (5×5).
- Uses Otsu's method to determine a global threshold automatically.
- Applies Binary Inverse thresholding.

**Method 2 — Median Filter + Adaptive Gaussian Thresholding**

- Applies Median Filter (5×5).
- Uses Adaptive Gaussian Thresholding.
- Block Size: 51.
- Constant C: 5.
- Uses Binary Inverse thresholding.

**Method 3 — Median Filter + Morphological Black-Hat + Otsu**

- Applies Median Filter (5×5).
- Applies morphological Black-Hat transformation.
- Uses an elliptical structuring element of 251×251.
- Applies Otsu thresholding to the resulting image.

### 5.3 Evaluation Metrics

The segmentation results are evaluated using four metrics:

- **Intersection over Union (IoU):** Measures the overlap between predicted segmentation and ground truth.
- **Dice Coefficient:** Measures the similarity between predicted and ground truth regions.
- **Precision:** Measures the proportion of predicted foreground pixels that are correctly identified.
- **Recall:** Measures the proportion of ground truth foreground pixels successfully detected.

All reported metrics represent the average of per-image evaluation scores.

## 6. Experimental Results

### 6.1 Final Testing Results

The following table presents the performance of all three methods on 123 testing samples.

| Method | Mean IoU | Mean Dice | Precision | Recall |
|---|---:|---:|---:|---:|
| Median + Otsu | **0.1614** | **0.2621** | **0.2089** | **0.4613** |
| Median + Adaptive | 0.1075 | 0.1885 | 0.1638 | 0.2925 |
| Median + Black-Hat + Otsu | 0.1399 | 0.2319 | 0.1860 | 0.4196 |

### 6.2 Best Performing Method

Based on the final testing results, Median Filter + Global Otsu Thresholding achieved the highest scores across all four evaluation metrics.

This indicates that the simpler global thresholding approach performed better than the adaptive and morphological approaches under the experimental conditions.

### 6.3 Qualitative Results

The following visualization presents segmentation comparisons between the original images, ground truth masks, and the three implemented methods.

![ROADVISION Qualitative Testing Results](results/qualitative_testing_results.png)

## 7. Validation Results

The validation experiment was conducted using 124 samples to compare the three segmentation approaches.

| Method | Mean IoU | Mean Dice |
|---|---:|---:|
| Median + Otsu | **0.1683** | **0.2668** |
| Median + Adaptive | 0.1059 | 0.1867 |
| Median + Black-Hat + Otsu | 0.1458 | 0.2349 |

The validation results are consistent with the final testing results, where Median + Otsu remained the best-performing approach.

## 8. Limitations

Despite the experimental results, this project has several limitations:

- Road surface textures can produce false positive segmentation regions.
- Variations in illumination can affect thresholding performance.
- Bright and dark pothole appearances are challenging for fixed thresholding strategies.
- Classical image processing techniques have limited ability to distinguish complex visual patterns.
- Evaluation is limited to one selected frame per video rather than the entire video sequence.
- The segmentation performance is not yet sufficient for operational road monitoring.

## 9. Future Improvements

Potential improvements include:

- Exploring additional image enhancement techniques.
- Investigating improved morphological operations.
- Implementing more robust segmentation strategies.
- Comparing classical image processing with machine learning or deep learning approaches.
- Extending evaluation to multiple frames from each video.

## 10. Repository Structure

```text
ROADVISION/
│
├── README.md
├── .gitignore
├── ROADVISION_Experiment.ipynb
│
└── results/
    ├── blackhat_kernel_validation.csv
    ├── final_test_per_image.csv
    ├── final_test_summary.csv
    ├── qualitative_testing_results.png
    └── validation_comparison.csv
```

## 11. How to Run

This project is developed using Google Colab.

1. Clone or download this repository.
2. Open `ROADVISION_Experiment.ipynb` in Google Colab.
3. Prepare the pothole video dataset separately.
4. Mount Google Drive if using the original notebook workflow.
5. Update the dataset ZIP path in the notebook.
6. Run the notebook cells sequentially.

Install the required Python libraries if they are not already available:

```bash
pip install numpy pandas matplotlib opencv-python scikit-learn Pillow
```

## 12. Author

**Deciblue**

Academic Computer Vision Project  
Digital Image Processing — Final Examination Project

---

*ROADVISION is an academic prototype developed for experimentation and learning purposes. It is not intended to replace professional road inspection systems.*
