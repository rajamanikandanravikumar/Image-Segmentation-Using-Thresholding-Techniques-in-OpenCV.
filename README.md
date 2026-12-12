# Image Segmentation Using Thresholding Techniques in OpenCV

## Overview

This project demonstrates how to separate foreground and background regions of an image using different thresholding techniques in OpenCV. It compares Global Thresholding, Adaptive Mean Thresholding, Adaptive Gaussian Thresholding and Otsu's Thresholding.

## Aim

To understand how different thresholding techniques work and compare their results on the same input image.

## Tools and Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Anaconda Navigator
- Jupyter Notebook

## Development Environment

I used Anaconda Navigator with a dedicated environment for my OpenCV projects. I launched Jupyter Notebook from this environment to write, execute and visualize the program.

## Procedure

1. **Image Loading and Preprocessing:** Import the required libraries, load the input image and convert it into grayscale.

2. **Global Thresholding:** Apply a fixed threshold value to separate foreground and background pixels.

3. **Adaptive Thresholding:** Apply Adaptive Mean and Adaptive Gaussian Thresholding, which calculate threshold values for different regions of the image.

4. **Otsu's Thresholding:** Automatically calculate a threshold value based on the pixel intensity distribution and segment the image.

5. **Result Comparison:** Display the original grayscale image and all four thresholded images to compare their results.

## Results

The project displays the original grayscale image along with the results of all four thresholding methods. Global and Otsu's thresholding separate broad bright and dark regions, while adaptive thresholding highlights more local details in the input image.

## How to Run

- Download the notebook and input image.
- Open Anaconda Navigator and select the environment with the required libraries installed.
- Launch Jupyter Notebook and open the project notebook.
- Make sure the input image path is correct and run the cells in order.

## Conclusion

This project helped me understand the basics of image segmentation using OpenCV and the differences between fixed, adaptive and automatically selected threshold values.
