# AI Expense Categorization System

An AI-powered expense categorization project that uses machine learning to predict the category of household expenses from transaction descriptions, payment modes, and amounts. It includes a Gradio web interface for single-transaction prediction and batch CSV categorization.

## Project Overview

The project trains and compares multiple classification models, selects the model with the highest macro F1-score on the test set, evaluates its performance, and saves the trained pipeline for later use.

The notebook contains two main stages:

1. **Model training and evaluation** – loads and cleans transaction data, prepares features, trains candidate models, evaluates the best model, and saves the model and test predictions.
2. **Gradio web application** – loads the trained model and provides an interactive interface for predicting individual expenses or categorizing uploaded CSV files.

## Features

- Predict an expense category from a transaction description, amount, and payment mode.
- Compare Logistic Regression, Calibrated Linear SVM, and Random Forest.
- Select the best candidate using macro F1-score.
- Preprocess transaction text with TF-IDF, including unigrams and bigrams.
- Transform and scale transaction amounts.
- Encode payment modes with one-hot encoding.
- Display prediction confidence.
- Mark predictions as **Auto-Tagged** or **Needs Review** based on a configurable confidence threshold.
- Categorize multiple transactions by uploading a CSV file.
- Display batch summary metrics and visualizations.
- Export categorized transactions as a CSV file.
- View model information and prediction history in the Gradio interface.

## Technologies Used

- Python
- Jupyter Notebook / Google Colab
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Joblib
- Gradio

## Machine Learning Workflow

1. Load the transaction dataset.
2. Keep expense records and clean the required fields.
3. Prepare the target category and input features:
   - `description`
   - `mode`
   - `amount`
4. Split the data into training and test sets using a stratified split.
5. Train and compare:
   - Logistic Regression
   - Calibrated Linear SVM
   - Random Forest
6. Select the model with the highest macro F1-score.
7. Evaluate the selected model using a classification report, accuracy, macro F1-score, and confusion matrix.
8. Save the trained pipeline as `expense_categorizer_model.joblib`.
9. Use the saved pipeline in the Gradio application.

The notebook uses a default test size of 20%, random seed of 42, and confidence threshold of 0.60. These settings can be changed in the training cell.

## Dataset

The training notebook expects a CSV file named:

`Daily Household Transactions.csv`

The training data is expected to contain these columns:

| Column | Purpose |
|---|---|
| `Mode` | Payment mode or account |
| `Category` | Target expense category |
| `Subcategory` | Optional detail used in the description |
| `Note` | Transaction note or description |
| `Amount` | Transaction amount |
| `Income/Expense` | Used to select expense records |

The training cell attempts to locate the CSV in Google Colab storage or Google Drive and otherwise asks you to upload it.

**Dataset note:** The dataset is not included in this repository. Add your own authorized dataset when running the project. Do not commit private financial or personal transaction records to GitHub.

## Installation and Setup

### Option 1: Google Colab (recommended for the supplied notebook)

1. Upload the notebook to Google Colab.
2. Upload `Daily Household Transactions.csv` when prompted, or place it in the Google Drive location expected by the notebook.
3. Run the first training cell.
4. Wait for model training, comparison, and evaluation to finish.
5. The notebook saves the trained model as `expense_categorizer_model.joblib`.
6. Run the Gradio frontend cell. It uses the in-memory trained pipeline when available, or loads the saved model.

### Option 2: Local Python environment

Create and activate a virtual environment, then install the required packages:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn joblib gradio jupyter
```

Open the notebook:

```bash
jupyter notebook
```

**Important:** The supplied notebook uses `google.colab` for Google Drive mounting and file uploads. Those parts are designed for Google Colab and will need adjustment before running locally. The Gradio frontend also expects the trained model file to be available.

## Using the Gradio Application

After the model is loaded and the frontend cell is run, open the Gradio app link.

### Single Transaction

1. Enter a transaction description.
2. Enter a positive expense amount.
3. Select the payment mode.
4. Set the confidence threshold if required.
5. Run the prediction.
6. Review the predicted category, confidence, and status.

### Batch CSV Upload

1. Upload a CSV file.
2. Choose whether to combine subcategory and note fields when available.
3. Choose whether to filter for expense transactions when the relevant column exists.
4. Set the confidence threshold.
5. Select **Categorize CSV**.
6. Review the summary, charts, and categorized records.
7. Download the output CSV.

The batch interface supports common description and amount column names and can use a payment mode column when provided. See the notebook's batch categorization function for the exact column-detection behavior.

## Generated Files

The training notebook creates:

- `expense_categorizer_model.joblib` – trained scikit-learn pipeline.
- `test_predictions_output.csv` – test-set predictions, confidence scores, and statuses.

The Gradio batch interface creates a categorized CSV output for download.

Generated model files, data files, temporary outputs, and notebook checkpoints should generally not be committed to the source repository.

## Repository Structure

A suggested repository layout:

```text
AI-Expense-Categorization/
├── README.md
├── .gitignore
├── Untitled0 (3).ipynb
├── Daily Household Transactions.csv   # local/private; do not commit
└── expense_categorizer_model.joblib   # generated; do not commit
```

You may rename the notebook to something clearer, such as `AI_Expense_Categorization.ipynb`.

## Notes and Limitations

- Predictions depend on the quality and coverage of the training data.
- A confidence score is the model's estimated probability, not a guarantee that the category is correct.
- Predictions below the selected threshold are flagged for manual review.
- The model can perform poorly on unfamiliar descriptions, payment modes, or categories not represented in its training data.
- Review categorized financial records before using them for bookkeeping or financial decisions.
- Keep the dataset and trained model secure if they contain sensitive information.

## License

Add a license file if you intend to distribute or reuse this project publicly. Until a license is added, do not assume that the repository grants permission to reuse the code.
