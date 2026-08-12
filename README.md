# Fashion MNIST CNN (Python & R)

A 6-layer Keras CNN, implemented as a class in both Python and R, to classify Fashion MNIST.

## Files
- `fashion_cnn.py` — Python `FashionCNN` class
- `fashion_cnn.R` — R `FashionCNN` R6 class

## Architecture (6 layers)
1. Conv2D (32, 3x3, ReLU)
2. MaxPooling2D (2x2)
3. Conv2D (64, 3x3, ReLU)
4. MaxPooling2D (2x2)
5. Dense (128, ReLU)
6. Dense (10, Softmax)

(Flatten reshapes between the conv and dense layers but isn't counted — no trainable params.)

## Running the Python version
1. Install dependencies: `pip install tensorflow numpy matplotlib`
2. Run: `python fashion_cnn.py`
3. This loads the data, builds and trains the model, evaluates it, and saves a prediction plot for 3 test images.

## Running the R version
1. Install dependencies: `install.packages(c("R6", "keras3"))` then `keras3::install_keras()` (one-time TensorFlow backend setup)
2. Run: `Rscript fashion_cnn.R`
3. Same steps as the Python version — note R uses 1-based indexing.

## Notes
- Python script was tested end-to-end; R script mirrors the same logic using standard `keras3`/R6 syntax.
- Both need internet access on first run to download Fashion MNIST (~30MB).
