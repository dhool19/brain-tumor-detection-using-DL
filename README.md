# Brain Tumor MRI Classification with VGG16

This project uses transfer learning to classify brain MRI images into four categories: glioma, meningioma, pituitary tumor, and no tumor. The notebook covers data loading, model training, test-set evaluation, and example predictions.

## Dataset

The notebook downloads Masoud Nickparvar’s [Brain Tumor MRI Dataset on Kaggle](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) using KaggleHub. It splits the dataset’s `Training` directory 80/20 for training and validation and uses the supplied `Testing` directory for final evaluation.

| Split | Images loaded in the notebook |
| --- | ---: |
| Training | 4,480 |
| Validation | 1,120 |
| Test | 1,600 |

## Model and Training

- Loads MRI images as 224 × 224 RGB inputs in batches of 20.
- Applies data augmentation during training, followed by VGG16 preprocessing.
- Uses a VGG16 backbone pretrained on ImageNet and fine-tunes the convolutional layers in blocks 4 and 5.
- Adds a classification head with flattening, dropout, a 128-unit ReLU layer, and a four-class softmax output.
- Trains with Adam at a learning rate of 0.0001 and sparse categorical cross-entropy. Early stopping monitors validation accuracy with a patience of four epochs and restores the best weights.

## Results

| Metric | Recorded notebook run |
| --- | ---: |
| Best validation accuracy | 97.23% at epoch 15 |
| Test accuracy | 93.12% |
