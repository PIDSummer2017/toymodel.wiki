The Toydata directory contains a generator for test training images.

The file toydatabasic.py contains build functions for the four basic shapes available for training: square, triangle, horizontal line and vertical line, as well as a function to build the image containing shapes. 

The size of the images and shapes can be adjusted through the parameters in toydata_varconfig.py. The default parameters generate 28 x 28 pixel images containing shapes of base length 5 pixels.

These shapes are assembled and labeled in different structures depending on the desired network architecture.

For classification using the softmax regression algorithm, the file classification_image_gen.py should be used to generate training and test data. This file contains a function make_classification_images() which generates a variable batch of images of a single shape, labeled with a 1D array corresponding to shape type present. The function has the option of generating either four or eight image classes, in order to enable gradual testing of network capability. The four image option generates images of either squares, triangles, horizontal lines or vertical lines. In comparison, the eight image option allows for another four image classes where the multiplicity of each shape is doubled. In the case of classification_image_gen.py, note that two of a given shape is recognized as an entirely distinct image class from the single shape image.

For multiclass training using the sigmoid regression algorithm, multiple_image_gen.py should be used for training and test data.