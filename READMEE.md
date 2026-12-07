# Student Academic Performance Prediction

This project uses machine learning to predict students' academic
performance using a real dataset.

It compares two algorithms: - Random Forest - Neural Network (MLP)

The aim is to check how well the two models can classify students into
low or high academic performance.

## Dataset

The project uses `StudentPerformanceFactors.csv`.

The dataset contains information such as: - Hours studied - Attendance -
Sleep hours - Previous scores - Tutoring sessions - Parental
involvement - Access to resources - Other student and school-related
factors

When you run the notebook in Google Colab, you will be asked to upload
the CSV file.

## Project steps

The notebook performs the following steps:

1.  Loads and explores the dataset.
2.  Cleans the data and removes duplicate rows.
3.  Corrects values outside the expected ranges.
4.  Handles missing values.
5.  Detects and limits outliers using the IQR method.
6.  Converts categorical data into numbers.
7.  Divides students into two performance classes using the median of
    `Exam_Score`:
    -   `0`: Low performance
    -   `1`: High performance
8.  Splits the data into training and testing sets.
9.  Trains the Random Forest and Neural Network models.
10. Evaluates and compares the two models.

## Evaluation metrics

The models are evaluated using:

-   **Accuracy:** The overall percentage of correct predictions.
-   **Precision:** How reliable the positive predictions are.
-   **Recall:** How many of the actual positive cases the model
    identifies.
-   **F1-score:** A balance between precision and recall.

The notebook also displays ROC-AUC, cross-validation results, confusion
matrices, and feature importance.

## Results and output

All main results are displayed together in the Google Colab notebook
after the code runs. This includes the data samples, model comparison
table, and graphs.

You do not need to arrange the results into separate sections or create
an output folder manually. The code automatically creates an `output`
folder in Colab and saves these generated files in it:

-   `students_clean.csv` -- cleaned dataset.
-   `students_model_ready.csv` -- prepared data used for modeling.
-   `model_comparison.csv` -- evaluation results for both models.
-   `fig_model_comparison.png` -- graph comparing the evaluation
    metrics.
-   `fig_confusion_matrices.png` -- confusion matrices for both models.
-   `fig_feature_importance.png` -- feature importance graph.

## How to run the project

1.  Open the notebook in Google Colab.
2.  Run the code.
3.  Upload `StudentPerformanceFactors.csv` when prompted.
4.  Wait for the models to train.
5.  View the results and graphs displayed in the notebook.

## Libraries used

-   Python
-   pandas
-   NumPy
-   Matplotlib
-   scikit-learn
-   Google Colab

## Note
The project uses the median exam score to create the two performance
classes. So, it predicts whether a student's performance is in the low
or high group; it does not predict an exact exam score.