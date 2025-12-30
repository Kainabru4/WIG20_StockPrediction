# 📈 Sentiment-Driven Market Prediction & WIG20 Stock Forecasting

This project investigates the relationship between financial sentiment and stock market movements, focusing on the WIG20 index. It combines NLP-based sentiment analysis with technical indicators and compares the effectiveness of LSTM and SVM models in time-series prediction.

---

## 📂 Project Structure

```
data/
├── processed/                   # Cleaned and engineered datasets
│   ├── dataset_1y.csv
│   ├── dataset_5y.csv
│   ├── dataset_binary.csv
│   ├── dataset_neutral.csv
│   ├── dataset_so_pmi.csv
│   ├── sentiment.csv
│   └── technical_indicators.csv
├── raw/                         # Raw data including articles and stock info
│   ├── articledata.json
│   ├── articledata_2.json
│   ├── slownikWydzwieku.csv
│   ├── wig20_5d.csv
│   └── wig20_5w.csv
notebooks/                       # Jupyter notebooks for development
│   ├── datasets.ipynb
│   ├── eda.ipynb
│   ├── indicators.ipynb
│   ├── models.ipynb
│   └── nlp.ipynb
requirements.txt                 # Required packages
```

---

## ⚙️ Installation

### Clone the repository:

**Linux/macOS:**

```
git clone https://github.com/Kainabru4/WIG20-Stock-Analysis.git
cd WIG20-Stock-Analysis
```

**Windows (PowerShell)**

```
git clone https://github.com/your-username/sentiment-market-prediction.git](https://github.com/Kainabru4/WIG20-Stock-Analysis)
cd WIG20-stock-market prediction
```

### Create a virtual environment and install dependencies:

**Linux/macOS**

```
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```

**Windows (PowerShell)**

```
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

---

## 🧪 Notebooks Overview

- `datasets.ipynb`: Loads and merges raw sentiment and financial data.
- `eda.ipynb`: Visualizes sentiment trends and stock performance.
- `indicators.ipynb`: Calculates technical indicators (e.g. RSI, MACD).
- `models.ipynb`: Trains and evaluates machine learning/LSTM models.
- `nlp.ipynb`: Applies NLP to extract sentiment from news articles.
=======
- `eda.ipynb`: Visualizes sentiment trends and stock performance.
- `indicators.ipynb`: Calculates technical indicators (e.g. RSI, MACD).
- `nlp.ipynb`: Applies NLP to extract sentiment from news articles.
- `datasets.ipynb`: Merges sentiment and financial data into apropiate dataset.
- `models.ipynb`: Trains and evaluates machine learning/LSTM models.

---

## 📊 Data Sources

- **Articles**: JSON files containing news article data.
- **Stock Data**: CSV files containing WIG20 index historical data.
- **Sentiment Dictionary**: Polish sentiment lexicon (slownikWydzwieku.csv).

---

## 🧠 Modeling Approach

The project utilizes:
- Sentiment analysis from news articles.
- Feature engineering from technical indicators.
- SVM and LSTM models for time-series forecasting.
- Evaluation metrics.

---

## 📦 Requirements

See `requirements.txt` for a full list of dependencies, including:
- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`, `seaborn`
- `tensorflow` / `keras`
- `nltk` or `spacy` for NLP

---

## 👥 Author: Filip Urbaniak

---
