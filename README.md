# D2C Customer Churn Prediction

This repository contains a churn prediction model built for a direct-to-consumer (D2C) business. The project includes exploratory analysis, model training, evaluation artifacts, and supporting datasets.

## Project Structure

- `churn_model.ipynb` - Main Jupyter notebook for data exploration, feature engineering, model training, and evaluation.
- `model.pkl` - Serialized trained churn prediction model.
- `requirements.txt` - Python package dependencies needed to run the notebook and reproduce results.
- `model_card.md` - Model documentation and summary of performance.
- `error_analysis.md` - Analysis of model errors, limitations, and insights.
- `metrics.json` - Saved model evaluation metrics.
- `churn_labels.csv` - Target label information for churn status.
- `customers.csv` - Customer profile data.
- `orders.csv` - Purchase history and order information.
- `support_tickets.csv` - Customer support interaction records.
- `web_events_snapshot.csv` - Web event activity data.

## Installation

Recommended: create and activate a Python virtual environment.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Usage

1. Open `churn_model.ipynb` in Jupyter Notebook or JupyterLab.
2. Follow the notebook sections for data loading, exploratory analysis, feature engineering, model training, and evaluation.
3. Review `model_card.md` for the model summary and `error_analysis.md` for insights into model performance.

## Notes

- The notebook uses dataset files in the repository root.
- `model.pkl` contains the trained model and can be loaded for inference if needed.
- Ensure you have the required Python packages installed from `requirements.txt`.

## Contact

For questions about this project, review the notebook and markdown notes provided in the repository.
