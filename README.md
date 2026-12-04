# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look

Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!

## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.

Feel free to fork, contribute, or customize this project for your creative needs!
## program
```
# Import libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the face image
faceImage = cv2.imread('face.webp')
assert faceImage is not None, "face.webp not found"

# Load the sunglass image with alpha channel
glassPNG = cv2.imread('sunglass.webp', cv2.IMREAD_UNCHANGED)
assert glassPNG is not None, "sunglass.webp not found"
assert glassPNG.shape[2] == 4, "Sunglass image needs an alpha channel"

# Eye region settings (change these to adjust the fit)
glassWidth, glassHeight = 350, 77
eyeCenterX, eyeCenterY = 501, 386

x1 = eyeCenterX - glassWidth // 2
y1 = eyeCenterY - glassHeight // 2
x2, y2 = x1 + glassWidth, y1 + glassHeight

# Crop the empty transparent border, then resize
ys, xs = np.where(glassPNG[:, :, 3] > 20)
glassPNG = glassPNG[ys.min():ys.max()+1, xs.min():xs.max()+1]
glassPNG = cv2.resize(glassPNG, (glassWidth, glassHeight), interpolation=cv2.INTER_AREA)

# Separate the color and alpha channels
glassBGR = glassPNG[:, :, 0:3]
glassMask1 = glassPNG[:, :, 3]

# 3-channel mask with values in [0, 1]
glassMask = cv2.merge((glassMask1, glassMask1, glassMask1)).astype(np.float32) / 255

# Blend the sunglass with the eye region
result = faceImage.copy()
eyeROI = result[y1:y2, x1:x2]
maskedEye = np.uint8(eyeROI * (1 - glassMask))
maskedGlass = np.uint8(glassBGR * glassMask)
result[y1:y2, x1:x2] = cv2.add(maskedEye, maskedGlass)

# Save the result
cv2.imwrite('result.jpg', result)

# Display original and final images
plt.figure(figsize=[12, 8])
plt.subplot(121); plt.imshow(faceImage[:, :, ::-1]); plt.title("Original Image"); plt.axis('off')
plt.subplot(122); plt.imshow(result[:, :, ::-1]); plt.title("With Sunglasses"); plt.axis('off')
plt.tight_layout()
plt.show()
```
## output

### face

<img width="312" height="347" alt="image" src="https://github.com/user-attachments/assets/b4333f41-a4e1-4473-ad01-1a970bb9eee5" />
### sunglass

<img width="432" height="183" alt="image" src="https://github.com/user-attachments/assets/bf599d7e-6181-483b-b65b-f54238b67f1b" />


<img width="956" height="168" alt="image" src="https://github.com/user-attachments/assets/03cd37f1-f43d-4809-ba1c-89531c639bf4" />
## final output

<img width="1260" height="705" alt="image" src="https://github.com/user-attachments/assets/9032b9a5-4db3-4c57-8520-fb4a1bb2371e" />
