LAB 11 – MORPHOLOGICAL OPERATIONS Objective of the Lab 

The objective of this lab is to study and apply morphological operations on binary images in order to understand how image shapes can be modified, enhanced, and analyzed. These operations help in noise removal, boundary detection, hole filling, and shape detection.

Tools Used 

Python

OpenCV library

NumPy library

Matplotlib library

Theory 

Morphological operations are image processing techniques that focus on the structure and shape of objects in an image. These operations are mainly applied to binary images, where objects are represented in white and the background in black. A structuring element (kernel) is used to determine how pixels are processed.

Image Preprocessing 

Before applying morphological operations, the image is preprocessed by:

Reading the image

Converting it into grayscale

Converting the grayscale image into a binary image

This preprocessing step is necessary because morphological operations work effectively on binary images.

Morphological Operations Performed 1. Erosion 

Erosion reduces the size of white objects in a binary image. It removes small white noises and thin connections between objects. After erosion, object boundaries appear thinner.

2. Dilation 

Dilation increases the size of white objects. It fills small gaps and connects broken parts of objects. Dilation is useful when objects need to be emphasized.

3. Opening Operation 

Opening is a combination of erosion followed by dilation. It is mainly used to remove small noise while preserving the shape and size of the main objects in the image.

4. Closing Operation 

Closing is a combination of dilation followed by erosion. It helps in filling small holes inside objects and connecting nearby objects.

5. Boundary Extraction 

Boundary extraction is used to detect the edges of objects in a binary image. This operation highlights only the outer boundary of objects while removing interior regions.

6. Hole Filling 

Hole filling is performed to fill internal gaps or holes inside objects. This makes the objects appear solid and continuous.

7. Noise Removal 

Noise removal is achieved by applying opening followed by closing. This removes unwanted small objects and smoothens the image for better analysis.

8. Shape Detection 

Shape detection is performed using a larger structuring element. This allows only large and meaningful shapes to remain while eliminating smaller irrelevant objects.

Functionalities Achieved 

Noise reduction

Object enhancement

Boundary detection

Hole filling

Shape analysis

Shape detection

Applications 

Medical imaging

Object recognition

Document image processing

Computer vision systems

Industrial inspection

Conclusion 

This lab demonstrated the importance of morphological operations in image processing. By applying different operations, the structure of objects was effectively modified and analyzed. Morphological techniques play a vital role in noise removal, object detection, and image enhancement tasks.

