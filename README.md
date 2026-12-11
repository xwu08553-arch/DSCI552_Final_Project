# DSCI 552 Final Project

**Author:** Xinyi Wu

## Transfer Learning for Image Classification

This project compares four pre-trained models for seven-class scene classification using TensorFlow and Keras.

- ResNet50
- ResNet101
- EfficientNetB0
- VGG16

## Files

- `Wu_Xinyi_Final_Project.ipynb`: Executed notebook with source code, training results, evaluation metrics, and figures.
- [Datasets and Model Checkpoints](https://drive.google.com/drive/folders/1T0tyBm5z8pM9TqIF-x9gqzIpoGILy1EW)

## Test Results

| Model | Accuracy | F1-score |
|---|---:|---:|
| ResNet50 | 0.9244 | 0.9267 |
| ResNet101 | 0.9226 | 0.9251 |
| EfficientNetB0 | 0.9121 | 0.9141 |
| VGG16 | 0.8868 | 0.8886 |

## Execution

Open the notebook in Google Colab with GPU acceleration. Copy the project files to Google Drive and update `SAVE_DIR` if necessary. Run the preprocessing and model definition cells before evaluation. Training cells can be skipped when using the saved checkpoints.
