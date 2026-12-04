# Ex.No:10-IMPLEMENTATION OF OPENING AND CLOSING
### Aim :
To implement morphological operations such as Opening and Closing on an image using OpenCV and Python.
### Developed By : LOKESH S
### Register Number : 212224240079
### Procedure :
1. Import the required libraries: OpenCV, NumPy, and Matplotlib.
2. Create a blank image of size 500 × 500 pixels.
3. Add text to the image using the cv2.putText() function.
4. Create a 3 × 3 kernel using NumPy.
5. Display the input image using Matplotlib.
6. Perform the Opening operation using cv2.MORPH_OPEN (erosion followed by dilation).
7. Display the resulting image.
8. Perform the Closing operation using cv2.MORPH_CLOSE (dilation followed by erosion).
9. Display the final output image.
### Program :
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'VIMALRAJ B', (150, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('on')

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('on')
# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('on')
```
### Ouput :
### Input image with Text
<img width="393" height="404" alt="image" src="https://github.com/user-attachments/assets/ef0a9ec1-06da-440e-a3ef-ef2d9a5a1ca9" />


### Opening Operation
<img width="389" height="408" alt="image" src="https://github.com/user-attachments/assets/27645b08-05cd-42f2-a823-234d83419d14" />


### Closing Operation
<img width="441" height="451" alt="image" src="https://github.com/user-attachments/assets/701005ea-d102-41e4-b67b-2590d8ce8508" />


### Result :
Thus, the morphological operations Opening and Closing were successfully implemented using OpenCV and Python. The input image and the outputs of both operations were displayed successfully.
