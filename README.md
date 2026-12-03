# Exp-10--Record-IMPLEMENTATION-OF-OPENING-AND-CLOSING

### NAME: BAVYA SRI B
### REG NO: 212224230034

## Aim

To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

The program performs the following operations:

- Morphological Opening
- Morphological Closing

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Create or load an input image containing foreground objects.

### Step 3:

Display the original image.

### Step 4:

Create a structuring element (kernel) of suitable size.

### Step 5: Opening Operation

- Apply the Opening operation using the structuring element.
- Opening consists of Erosion followed by Dilation.
- Remove small foreground noises while preserving the shape of larger objects.
- Display the opened image.

### Step 6: Closing Operation

- Apply the Closing operation using the structuring element.
- Closing consists of Dilation followed by Erosion.
- Fill small holes and gaps within foreground objects.
- Display the closed image.

### Step 7:

Compare the original, opened, and closed images.

## Program

#### Developed By

**Name:** BAVYA SRI B

**Register No:** 212224230034

```PYTHON

import cv2
import numpy as np
import matplotlib.pyplot as plt
image = np.zeros((500, 500, 3), dtype=np.uint8)
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'BAVYA SRI B', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
kernel = np.ones((3, 3), np.uint8)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  
plt.title("Input Image with Text")
plt.axis('off')
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  
plt.title("Opening Operation")
plt.axis('off')
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  
plt.title("Closing Operation")
plt.axis('off')

```

## Output

### Original Image

<img width="672" height="550" alt="image" src="https://github.com/user-attachments/assets/3fdee188-2d51-4748-be69-b3bc14dc660e" />

### Opening Operation

<img width="692" height="542" alt="image" src="https://github.com/user-attachments/assets/edaa0c88-432f-4074-920b-0905df35caad" />

### Closing Operation

<img width="677" height="550" alt="image" src="https://github.com/user-attachments/assets/94f3148a-6717-4d36-a3d1-8b53c80f3f4a" />

## Result

Thus, the morphological operations **Opening** and **Closing** are successfully implemented using OpenCV. 
