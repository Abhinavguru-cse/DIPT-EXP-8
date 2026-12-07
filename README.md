# Exp-8-Record-THRESHOLDING

## Name: ABHINAV GURU R

## Reg No: 212225040009

## Aim

To perform image thresholding using OpenCV and Python for segmenting an image using Global Thresholding, Adaptive Thresholding, and Otsu's Method.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

Step 1 Import all the necessary modules for the program.

Step 2 Read an image using the `cv2.imread()` function and convert the image into grayscale using `cv2.cvtColor()`.

Step 3 Apply Global Thresholding using `cv2.threshold()` with a threshold value of 127.

Step 4 Apply Adaptive Thresholding using `cv2.adaptiveThreshold()` with the Gaussian adaptive method.

Step 5 Apply Otsu's Thresholding using `cv2.threshold()` with `cv2.THRESH_OTSU` to determine the optimal threshold value automatically.

Step 6 Display the original image along with the Global Thresholding, Adaptive Thresholding, and Otsu's Method results using Matplotlib.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Read the image and convert to grayscale
image = cv2.imread('abi.jpeg')
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
_, global_thresholded = cv2.threshold(
    gray_image, 127, 255, cv2.THRESH_BINARY
)

# Step 4: Use Adaptive Thresholding to segment the image
# Apply adaptive thresholding using Gaussian method
adaptive_thresholded = cv2.adaptiveThreshold(
    gray_image,
    255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

# Step 5: Use Otsu's method to segment the image
# Apply Otsu's method for optimal thresholding
_, otsu_thresholded = cv2.threshold(
    gray_image,
    0,
    255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

# Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')

# Otsu's Method
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')

# Show the plot
plt.tight_layout()
plt.show()
```

## Output

**Input image**

<img width="470" height="641" alt="image" src="https://github.com/user-attachments/assets/e2b04c45-8e98-403b-8bc1-e9430eb2a417" />



**Global Thresholding**

<img width="455" height="630" alt="image" src="https://github.com/user-attachments/assets/97f1233a-9ab7-4284-83de-5177dadcc312" />


**Adaptive Thresholding**

<img width="543" height="648" alt="image" src="https://github.com/user-attachments/assets/23c5332f-b2a9-4689-8499-27292b837b4d" />


**Otsu's Method**

<img width="441" height="635" alt="image" src="https://github.com/user-attachments/assets/51acca9c-6bd4-4140-8398-d6d56394c068" />


## Result

Thus, the image thresholding experiment was performed successfully using OpenCV and Python. The image was segmented using Global Thresholding, Adaptive Thresholding, and Otsu's Method, and the results were displayed successfully.
