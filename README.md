# Cats vs Dogs Image Classification using CNN

## Objective
Build, train, and evaluate a Convolutional Neural Network (CNN) using TensorFlow/Keras
to classify images as either **cats** or **dogs**, and analyze the model's performance
using standard classification metrics.

## Dataset
**Cats vs Dogs Classification Dataset (Kaggle)**
https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset

Download the dataset and place it in the project as follows:

```
data/PetImages/Cat/*.jpg
data/PetImages/Dog/*.jpg
```

## Libraries Used
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- os, random (standard library)

## Methodology
1. **Data Understanding** — inspect folder structure, class distribution, sample images,
   and image dimensions.
2. **Data Preprocessing** — resize all images to 128x128, normalize pixel values to the
   [0, 1] range, and split the data into 80% training / 20% testing using
   `ImageDataGenerator`.
3. **Model Development** — build and train a custom CNN (architecture below).
4. **Model Evaluation** — compute accuracy, precision, recall, F1 score, confusion matrix,
   classification report, and training curves.
5. **Conclusion** — summary of findings and CNN theory.

## CNN Architecture

| Layer | Configuration |
|---|---|
| Conv2D | 32 filters, 3x3 kernel, ReLU |
| MaxPooling2D | 2x2 |
| Conv2D | 64 filters, 3x3 kernel, ReLU |
| MaxPooling2D | 2x2 |
| Conv2D | 128 filters, 3x3 kernel, ReLU |
| MaxPooling2D | 2x2 |
| Flatten | — |
| Dense | 128 units, ReLU |
| Dense (output) | 1 unit, Sigmoid |

**Compilation:**
- Optimizer: `Adam`
- Loss: `Binary Crossentropy`
- Metric: `Accuracy`

## Training Details
- Image size: 128 x 128 x 3
- Batch size: 32
- Epochs: 10
- Train/Test split: 80% / 20%
- Random seed: 42 (for reproducibility)

## Evaluation Metrics
- Test Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report
- Accuracy vs Epoch curve
- Loss vs Epoch curve

## Results
Results (accuracy, precision, recall, F1, and plots) are generated when the notebook is
run against the full dataset and saved automatically to the `outputs/` folder:
- `outputs/model_architecture.png`
- `outputs/confusion_matrix.png`
- `outputs/accuracy_vs_epoch.png`
- `outputs/loss_vs_epoch.png`

## Conclusion
This project demonstrates the full workflow of building a CNN for binary image
classification. Convolutional layers extract spatial features (edges, textures, shapes),
while pooling layers reduce dimensionality and add translation invariance. Compared to a
standard ANN, the CNN is far more parameter-efficient and spatially aware; its main
limitation is the need for large labeled datasets and significant compute to train well.
See the notebook's final section for the full discussion.

## How to Run
1. Clone/download this repository.
2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Download the dataset from Kaggle and place it at `data/PetImages/` (see structure below).
5. Launch Jupyter and run the notebook top to bottom:
   ```bash
   jupyter notebook Assignment-9.ipynb
   ```

## Folder Structure
```
.
├── Assignment-9.ipynb      # Main notebook (all 5 tasks)
├── README.md                # Project documentation (this file)
├── requirements.txt          # Python dependencies
├── data/
│   └── PetImages/
│       ├── Cat/
│       └── Dog/
└── outputs/                  # Auto-generated plots & saved artifacts
    ├── model_architecture.png
    ├── confusion_matrix.png
    ├── accuracy_vs_epoch.png
    └── loss_vs_epoch.png
```
