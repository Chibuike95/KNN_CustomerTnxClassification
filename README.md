Customer Transaction Classification

Overview
This project uses K-Nearest Neighbors (KNN) to classify customer transactions based on features. The model handles data imbalance with undersampling and evaluates performance using accuracy, F1 score, and confusion matrix metrics.

Dependencies
- Python 3.x
- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- imbalanced-learn

Data
The dataset used contains customer transaction features and target labels.

Code Structure
- Data loading and preprocessing
- Baseline model (Dummy Classifier)
- KNN model with undersampling (RandomUnderSampler)
- Model evaluation (accuracy, F1 score, confusion matrix, classification report)

Usage
1. Clone the repo and install dependencies.
2. Mount your Google Drive in Colab and update the file path.
3. Run the notebook to train and evaluate the model.

Results
- Baseline accuracy: ~50%
- KNN accuracy: ~75%
- Confusion matrix and classification report available in the notebook.
