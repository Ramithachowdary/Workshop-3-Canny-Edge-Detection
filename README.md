# WORKSHOP 3 - CANNY EDGE DETECTION

## Name: RAMITHA CHOWDARY S

## Reg No: 212224240130

## Aim

To implement the Canny edge detection algorithm on a sample image using Python and OpenCV, to discuss the detected edges and to study how the different parameter settings impact the result.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

Step 1 Import the necessary libraries (OpenCV, NumPy, Matplotlib).

Step 2 Load the sample image with `cv2.imread()` and convert it to grayscale with `cv2.cvtColor()`.

Step 3 Apply the Sobel, Laplacian and Canny edge detectors and display them together for comparison.

Step 4 Apply `cv2.Canny()` with different lower and upper hysteresis thresholds and count the edge pixels.

Step 5 Study the effect of Gaussian smoothing before Canny edge detection.

Step 6 Study the effect of the Sobel `apertureSize` used inside Canny.

Step 7 Display and discuss the results.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the image and convert it to grayscale
image = cv2.imread('ramitha.png')  # Replace with your image path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply Sobel edge detector
sobel_x = cv2.Sobel(gray_image, cv2.CV_64F, 1, 0, ksize=5)  # Sobel in x direction
sobel_y = cv2.Sobel(gray_image, cv2.CV_64F, 0, 1, ksize=5)  # Sobel in y direction
sobel_combined = cv2.magnitude(sobel_x, sobel_y)  # Combine both directions

# Apply Laplacian edge detector
laplacian = cv2.Laplacian(gray_image, cv2.CV_64F)

# Apply Canny edge detector
canny_edges = cv2.Canny(gray_image, 50, 150)

# Display results using Matplotlib
plt.figure(figsize=(12, 12))

# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')

# Sobel Edge Detection
plt.subplot(2, 2, 2)
plt.imshow(sobel_combined, cmap='gray')
plt.title('Sobel Edge Detection')
plt.axis('off')

# Laplacian Edge Detection
plt.subplot(2, 2, 3)
plt.imshow(np.abs(laplacian), cmap='gray')
plt.title('Laplacian Edge Detection')
plt.axis('off')

# Canny Edge Detection
plt.subplot(2, 2, 4)
plt.imshow(canny_edges, cmap='gray')
plt.title('Canny Edge Detection')
plt.axis('off')

plt.tight_layout()
plt.show()

# Canny with different (lower, upper) hysteresis thresholds
settings = [(30, 100), (50, 150), (100, 200), (150, 250)]

plt.figure(figsize=(12, 12))
for i, (low, high) in enumerate(settings, 1):
    edges = cv2.Canny(gray_image, low, high)
    plt.subplot(2, 2, i)
    plt.imshow(edges, cmap='gray')
    plt.title(f'Canny threshold1={low}, threshold2={high}')
    plt.axis('off')
    print(f'threshold1={low}, threshold2={high} -> edge pixels = {np.count_nonzero(edges)}')
plt.tight_layout()
plt.show()

# Effect of Gaussian blur (noise smoothing) before Canny edge detection
plt.figure(figsize=(12, 4))
for i, k in enumerate([1, 5, 9], 1):
    blurred = gray_image if k == 1 else cv2.GaussianBlur(gray_image, (k, k), 0)
    edges = cv2.Canny(blurred, 50, 150)
    plt.subplot(1, 3, i)
    plt.imshow(edges, cmap='gray')
    plt.title('No blur' if k == 1 else f'Gaussian blur {k}x{k}')
    plt.axis('off')
    print(('No blur' if k == 1 else f'Gaussian blur {k}x{k}') + f' -> edge pixels = {np.count_nonzero(edges)}')
plt.tight_layout()
plt.show()

# Effect of the Sobel aperture size used inside Canny (apertureSize)
plt.figure(figsize=(12, 4))
for i, a in enumerate([3, 5, 7], 1):
    edges = cv2.Canny(gray_image, 50, 150, apertureSize=a)
    plt.subplot(1, 3, i)
    plt.imshow(edges, cmap='gray')
    plt.title(f'apertureSize={a}')
    plt.axis('off')
    print(f'apertureSize={a} -> edge pixels = {np.count_nonzero(edges)}')
plt.tight_layout()
plt.show()
```

## Output

**Sobel, Laplacian and Canny edge detection**

<img src="output/01.png" alt="Sobel, Laplacian and Canny edge detection" width="500">

**Effect of the Canny threshold values**

<img src="output/02.png" alt="Effect of the Canny threshold values" width="500">

**Effect of Gaussian blur**

<img src="output/03.png" alt="Effect of Gaussian blur" width="500">

**Effect of apertureSize**

<img src="output/04.png" alt="Effect of apertureSize" width="500">


## Discussion

**Detected edges.** Sobel responds to horizontal and vertical intensity changes with thick edges, the Laplacian responds to rapid intensity changes in every direction but is noisy, while Canny gives thin, clean and well-connected edges that outline the face, hair, eyes, lips and the blazer collar.

**Effect of the parameters.**

- **Lower and upper thresholds:** a low threshold pair such as (30, 100) keeps many weak edges, including fine texture and noise, so the edge map is crowded. A high pair such as (150, 250) keeps only the strongest edges, so important details are lost. (50, 150) and (100, 200) give a good balance. Gradients above the upper threshold are always edges, gradients below the lower threshold are discarded and values in between are kept only when connected to a strong edge (hysteresis).
- **Gaussian blur:** smoothing before Canny removes noise and fine texture, so there are fewer spurious edges; too much blurring starts to remove genuine thin edges.
- **apertureSize:** a larger Sobel aperture inside Canny produces larger gradient magnitudes, so the same thresholds let many more pixels pass as edges (see the edge-pixel counts printed in the notebook); the thresholds must be raised when a larger aperture is used.


## Result

Thus, the Canny edge detection algorithm was implemented successfully using Python and OpenCV. The detected edges were discussed and the effect of the threshold values, Gaussian smoothing and aperture size on the result was studied.
