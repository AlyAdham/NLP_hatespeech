# Hate Speech Detection Evaluation Dashboard

A terminal-based dashboard for displaying and comparing model performance metrics for hate speech detection models.

## Features

- **Model Comparison Table**: Side-by-side comparison of all models with key metrics
- **Top Models Ranking**: Shows the best 3 performing models based on F1 score
- **Detailed Metrics**: In-depth performance metrics for each model
- **Best Model Highlight**: Emphasizes the top-performing model
- **Dataset Information**: Overview of training data and configuration

## Models Evaluated

- FastText (Baseline)
- BERTweet
- BERTweet Large  
- DistilBERT
- BERT Base
- DistilRoBERTa

## Metrics Displayed

- Recall (%)
- Precision (%)
- F1 Score (%)
- Accuracy (%)

## Installation

1. Install required dependencies:
```bash
pip install -r requirements.txt
```

2. Navigate to the dashboard directory:
```bash
cd dashboard
```

## Usage

Run the terminal dashboard:

```bash
python terminal_dashboard.py
```

### Sample Output

The dashboard provides color-coded, formatted output in your terminal:

```
================================================================================
                    HATE SPEECH DETECTION MODEL EVALUATION DASHBOARD                   
================================================================================

DATASET INFORMATION
--------------------
Train Data Size: 31,652
Test Data Size: 3,957
Validation Data Size: 3,956
Datasets: Davidson et al., Berkeley
Classes: Hate Speech, Not Hate Speech

MODEL PERFORMANCE COMPARISON
------------------------------
+----------------------+---------+------------+-----------+------------+
| Model                | Recall  | Precision  | F1 Score  | Accuracy   |
+======================+=========+============+===========+============+
| DistilRoBERTa        | 62.00%  | 75.00%     | 68.00%    | 81.00%     |
+----------------------+---------+------------+-----------+------------+
| BERTweet_large       | 62.00%  | 77.00%     | 69.00%    | 81.00%     |
+----------------------+---------+------------+-----------+------------+
| BERT Base            | 62.00%  | 74.00%     | 68.00%    | 77.00%     |
+----------------------+---------+------------+-----------+------------+
| DistilBERT           | 66.00%  | 60.00%     | 62.00%    | 77.00%     |
+----------------------+---------+------------+-----------+------------+
| BERTweet             | 62.20%  | 65.78%     | 63.94%    | 75.00%     |
+----------------------+---------+------------+-----------+------------+
| FastText (Baseline)  | 50.00%  | 68.00%     | 58.00%    | 75.00%     |
+----------------------+---------+------------+-----------+------------+

TOP PERFORMING MODELS
----------------------
1. DistilRoBERTa
   F1 Score: 68.00%
   Accuracy: 81.00%
   Best performing model, optimized hyperparameters

2. BERTweet_large
   F1 Score: 69.00%
   Accuracy: 81.00%
   BERTweet large model (355M params)

3. BERT Base
   F1 Score: 68.00%
   Accuracy: 77.00%
   BERT-base-uncased, 3 epochs
```

## Customization

To update the dashboard with new model results:

1. Edit `terminal_dashboard.py`
2. Update the `models_data` dictionary in the `ModelMetrics` class
3. Add new models or modify existing metrics

## Dependencies

- `tabulate`: For formatted table display
- `colorama`: For colored terminal output

## Notes

- The dashboard uses data from the project's README.md results
- Models are ranked by F1 score (primary evaluation metric)
- All metrics are displayed as percentages
- Terminal output is color-coded for better readability
