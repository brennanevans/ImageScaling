# ImageScaling

This is a Java project that increases an image's size using bilinear interpolation. You provide an image file and scale (for example 2 to make the image twice as wide and twice as tall) and it creates a new, larger image and saves it. The new pixels' colour values are interpolated from that of the pixels around them, so the result looks much less blocky than just repeating each pixel.

## How to run it

- You need a JDK (Java Development Kit) installed so that the javac and java commands work. No other libraries are needed.

- The example in Main.java scales a png file called test_png_image.png by 2 and saves the result as output.png. 
- It looks for the image in the folder you run the command from, so first copy the test image into the project folder. 
- Open a terminal in the ImageScaling folder and run these commands in order:
    - cp bin/image/test_png_image.png .
    - javac -d bin src/imagescaler/*.java
    - java -cp bin imagescaler.Main

- (On Windows use copy instead of cp)
- After it finishes you should see output.png in the same folder, which is the scaled image. 
- An error indicates the file you are trying to scale is not in the expected folder

- To scale your own image, open src/imagescaler/Main.java and change the line that calls Scaler.scaleImage. 
- The values are the path to your image, the name to save it as (without a file extension), the file type to save it as (for example png) and the scale
- Then compile and run again with commands 2 and 3

## Using it in your own code

- The Scaler class has a few versions of scaleImage that you can call.
- They all return a BufferedImage, and if you give them a save path they also write the file.
- You can also pass true as the last argument to treat the image as greyscale, which uses a faster algorithm.

## How it works

- In this explanation scale means the multiplier applied to the image size, for example 2.

1. The pixel data is read and put into a 2D or 3D list (2D if the image is greyscale, 3D otherwise).
2. A new empty list is created with (scale - 1) extra rows and columns between each of the original rows and columns. 
3. Each row of pixel data is resampled so there are (scale - 1) new points between each pair of original points, and these rows are placed into every (scale)th row of the new list.
4. Finally every column of the new list is resampled in the same way and the list is overwritten with these columns.

- The result has (scale - 1) new points between every original point and its neighbours. 
- These points change the RGB values gradually from one original pixel to the next, which gives a smooth gradient that is not noticeable on reasonably large images.

## Supported image types

- Any image type that stores its data as RGB values can be scaled.
- Images with alpha values, such as pngs, are supported too. Be careful when saving an image with alpha values as a file type that does not support them (for example png to jpg), because this will throw an exception.

- The output image is made with java.awt.image.BufferedImage, so it can only be saved as a file type that library supports.
