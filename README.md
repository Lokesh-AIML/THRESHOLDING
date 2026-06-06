# Thresholding

## Aim
To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm

### Step1:
Load the necessary packages.

### Step2:
Read the Image and convert to grayscale.

### Step3:
Use Global thresholding to segment the image.

### Step4:
Use Adaptive thresholding to segment the image.

### Step5:
Use Otsu's method to segment the image and display the results.

## Program

### Name : Lokeshwaran S
### Register No : 212224240080

### Load the necessary packages
```py
import cv2
import numpy as np
import matplotlib.pyplot as plt
```
### Read the Image and convert to grayscale
```py
# Step 2: Read the image and convert to grayscale
image = cv2.imread(r"C:\Users\waran\Downloads\tiger.jpg")  # Replace with your image file path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # Convert to grayscale
# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert from BGR to RGB for display
plt.title("Original Image")
plt.axis('off')
```
### Use Global thresholding to segment the image
```py
# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)
```
### Use Adaptive thresholding to segment the image
```py
# Step 4: Use Adaptive Thresholding to segment the image
# Apply adaptive thresholding using Gaussian method
adaptive_thresholded = cv2.adaptiveThreshold(gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)
```
### Use Otsu's method to segment the image 
```py
# Step 5: Use Otsu's method to segment the image
# Apply Otsu's method for optimal thresholding
_, otsu_thresholded = cv2.threshold(gray_image, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
```
### Display the results
#### Global Thresholding
```py
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')
```
<img width="647" height="251" alt="image" src="https://github.com/user-attachments/assets/77a8c682-b58c-461d-96a6-2838d3584c9d" />

#### Adaptive Thresholding
```py
# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')
```
<img width="677" height="258" alt="image" src="https://github.com/user-attachments/assets/248fdbcd-ce62-40d7-ad71-1634b05a58ff" />

#### Otsu's Method
```py
# Otsu's Method
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')
```
<img width="649" height="238" alt="image" src="https://github.com/user-attachments/assets/4aa86e09-a070-431c-a3dc-87eaadcd1c4c" />

```
# Show the plot
plt.tight_layout()
plt.show()
```

## Result
Thus the images are segmented using global thresholding, adaptive thresholding and optimum global thresholding using python and OpenCV.
