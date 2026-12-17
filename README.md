# Brain MRI classification

A TensorFlow CNN for binary classification of brain MRI images, with OpenCV preprocessing and model evaluation in Jupyter.

## Data

Place image files in `data/mri/yes/` and `data/mri/no/`. The loader treats every folder except `yes` as negative, so keep only these two folders.

## Run the [notebook](brain_mri.ipynb)

From the repository root, activate a fresh Python environment and run

```sh
python -m pip install -r requirements.txt
python -m jupyter lab brain_mri.ipynb
```

Run the cells from top to bottom to regenerate the outputs.

## Interpreting the results

OpenCV converts each image to RGB and resizes it to 128 × 128 pixels. The notebook trains a Keras CNN and reports test loss and accuracy. The split is by image. Patient independence has not been established. This educational example is unsuitable for clinical use.
