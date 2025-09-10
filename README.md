# Image-Augmentation

This project implements a system to apply image augmentation to a known dataset using the Albumentations library. It includes:

- ✅ A **sequential version**: Images are processed one at a time, applying to each a transformation.
- 🚀 Two **parallel version**: 
1. **Joblib with batching:** In the implemented parallel version, the dataset was divided into chunks and each worker received an entire batch of images to process sequentially. 
2. **GPU batching:** Images stacked into tensors and normalized on GPU; transforms still run on CPU. 

The project was developed and tested in Python using **Google Colab**.

## Usage

To run the notebook:

1. Open `image_augmentation.ipynb` in Google Colab
2. Run the cells that relate to the experiment you are interested in to view the original and transformed images and speedup graphs.


## Experiments

- Execution time / speedup as the number of cores varies
- Execution time / speedup as the number of images varies
- Execution time / speedup as the image resolution varies
- Execution time / speedup as the batch size varies

