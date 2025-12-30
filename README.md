<<<<<<< HEAD
# Sentiment-Driven Market Prediction

This project explores the relationship between financial sentiment and stock market movements using NLP and time-series modeling. It involves preprocessing textual and stock data, performing exploratory data analysis, calculating technical indicators, and building predictive models using deep learning techniques.
=======
# Comparative Analysis of Machine Learning Models Effectiveness in Predicting Stock Prices

This project aims to compare SVM's and LSTM's ability to correctly predict time-series data, more precisely prices of WIG20 stock index. It does so using different datasets and time frames. The prediction is based on technical idicators reflecting movement of prices and on sentiment of financial articles related to the index. Project involves preprocessing textual and stock data, performing exploratory data analysis, calculating technical indicators, and building predictive models using deep learning techniques as well as statistical test confirming validity of prediction.

---
>>>>>>> 17db5576a3c253250d71b68d0bd386c7bda24ee4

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
<<<<<<< HEAD
logs/                            # Training logs
lstm_directory/                  # LSTM tuning files
=======
>>>>>>> 17db5576a3c253250d71b68d0bd386c7bda24ee4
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

Clone the repository:

<<<<<<< HEAD
```bash
git clone https://github.com/your-username/sentiment-market-prediction.git
cd sentiment-market-prediction
=======
```powershell
git clone https://github.com/your-username/sentiment-market-prediction.git](https://github.com/Kainabru4/WIG20-Stock-Analysis)
cd WIG20-stock-market prediction
>>>>>>> 17db5576a3c253250d71b68d0bd386c7bda24ee4
```

Create a virtual environment and install dependencies:

<<<<<<< HEAD
```bash
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
=======
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
>>>>>>> 17db5576a3c253250d71b68d0bd386c7bda24ee4
pip install -r requirements.txt
```

---

## 🧪 Notebooks Overview

<<<<<<< HEAD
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
>>>>>>> 17db5576a3c253250d71b68d0bd386c7bda24ee4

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
<<<<<<< HEAD
- LSTM models for time-series forecasting.
- Evaluation metrics such as accuracy, precision, and AUC.
=======
- SVM and LSTM models for time-series forecasting.
- Evaluation metrics.
>>>>>>> 17db5576a3c253250d71b68d0bd386c7bda24ee4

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

<<<<<<< HEAD
## 👥 Authors

- [Your Name] - NLP & Modeling
- [Collaborator] - Data Collection & EDA

---

## 📄 License

This project is licensed under the MIT License.

---

## 🙏 Acknowledgements

- NBP (National Bank of Poland) for sentiment dictionary
- Warsaw Stock Exchange (GPW) for WIG20 data
=======
## 👥 Author: Filip Urbaniak

---
>>>>>>> 17db5576a3c253250d71b68d0bd386c7bda24ee4
