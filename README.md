# Potato Disease Classification

A convolutional neural network (CNN) that classifies potato leaf images into three classes: early blight, late blight and healthy. Early blight is caused by Alternaria solani and late blight by Phytophthora infestans; both can cause significant yield losses.

Dataset (as originally linked): https://www.kaggle.com/datasets/rizwan123456789/potato-disease-leaf-datasetpld

## Data
- PlantVillage potato images: 2,152 images, 3 classes (Potato___Early_blight, Potato___Late_blight, Potato___healthy)
- Images resized to 256 x 256 and rescaled to [0, 1]
- Split: 80% training, 10% validation, 10% test

## Model
- Sequential CNN in TensorFlow / Keras: six Conv2D (3x3, ReLU) + MaxPooling blocks, a Flatten layer, a 64-unit Dense layer and a 3-unit softmax output
- Data augmentation: random horizontal/vertical flip and random rotation (0.2)
- Optimiser: Adam; loss: sparse categorical cross-entropy; 50 epochs, batch size 32
- Trained in Google Colab

## Results
- Final epoch: about 98.96% training accuracy and 98.44% validation accuracy
- Held-out test split: 96.48% accuracy (loss 0.138)
- Precision, recall and F1-score were not computed in the notebook

## Limitations
- Small dataset from a single source; the test split comes from the same dataset, so performance on field photographs is unknown
- No pre-trained models or transfer learning were used

## Future work
- Evaluate on field-condition images (for example the PlantDoc dataset) and report per-class precision, recall and F1-score
- Try transfer learning and synthetic-data augmentation
- Deploy the model as a web or mobile app

## Files
- `Potato Disease Classification.ipynb`: full training and evaluation notebook
