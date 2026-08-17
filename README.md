# Real-Time Stock Market Prediction Pipeline

An end-to-end big-data and machine-learning project that streams stock market data, stores time-series observations, explores market behavior, and predicts future prices with an LSTM neural network.

## Project overview

This project combines real-time data engineering with time-series machine learning:

1. Yahoo Finance supplies historical and near-real-time stock data.
2. A Python producer publishes market events to Apache Kafka.
3. A Kafka consumer processes the events and writes them to InfluxDB.
4. Grafana-ready Flux queries support operational and market dashboards.
5. Jupyter notebooks perform exploratory analysis and train an LSTM forecasting model.
6. Predicted prices are written back to InfluxDB for comparison with observed prices.

## Architecture

```text
Yahoo Finance
      |
      v
Python Producer
      |
      v
Apache Kafka ----> Python Consumer ----> InfluxDB ----> Grafana
                                            ^
                                            |
Historical analysis ----> LSTM model ----> Predictions
```

## Repository structure

```text
.
|-- producer.py            # Fetches stock data and publishes Kafka events
|-- consumer.py            # Persists Kafka events to InfluxDB
|-- Stock_EDA.ipynb        # Exploratory stock-market analysis
|-- LSTM.ipynb             # LSTM training and price forecasting
|-- predicted.py           # Writes model predictions to InfluxDB
|-- predicted_stocks.csv   # Example prediction output
|-- Flux Queries.txt       # Dashboard queries for InfluxDB/Grafana
|-- requirements.txt       # Python dependencies
`-- .env.example           # Safe configuration template
```

## Technologies

- Python, pandas, NumPy, and yfinance
- Apache Kafka
- InfluxDB
- Grafana and Flux
- TensorFlow/Keras LSTM
- scikit-learn
- Jupyter Notebook, Matplotlib, and Seaborn

## Features

- Downloads 90 days of historical data for multiple stock symbols
- Polls minute-level market data during trading hours
- Streams keyed JSON events through Kafka
- Stores open, high, low, close, and volume measurements in InfluxDB
- Explores returns, moving averages, correlations, and price distributions
- Trains an LSTM model for multivariate stock-price forecasting
- Publishes predicted closing prices for dashboard visualization

## Prerequisites

- Python 3.10 or later
- Apache Kafka running locally or on a reachable server
- InfluxDB 2.x with an organization, bucket, and API token
- Grafana, optionally, for dashboard visualization

## Setup

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/Shreyasunkari17/Real-Time-Stock-Intelligence-Pipeline.git
cd Real-Time-Stock-Intelligence-Pipeline
python -m venv .venv
```

Activate the environment and install the dependencies:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env`, then replace the placeholder values with your environment settings. Never commit the completed `.env` file.

## Running the pipeline

Start Kafka and InfluxDB, then run the consumer:

```bash
python consumer.py
```

In a second terminal, start the producer:

```bash
python producer.py
```

After generating predictions from `LSTM.ipynb`, publish the example prediction file to InfluxDB:

```bash
python predicted.py
```

The queries in `Flux Queries.txt` can be adapted for Grafana panels that display volume, price ranges, moving averages, recent OHLC values, and model predictions.

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `KAFKA_BROKER` | Kafka bootstrap server | `localhost:9092` |
| `KAFKA_TOPIC` | Stock-event topic | `stock-data` |
| `KAFKA_GROUP` | Consumer group | `stock-group` |
| `STOCK_SYMBOLS` | Comma-separated ticker symbols | `AMZN,AAPL,GOOGL,MSFT,TSLA` |
| `INFLUXDB_URL` | InfluxDB server URL | `http://localhost:8086` |
| `INFLUXDB_TOKEN` | InfluxDB access token | Required |
| `INFLUXDB_ORG` | InfluxDB organization | `sjsu` |
| `INFLUXDB_BUCKET` | InfluxDB data bucket | `bigdata` |

## Security

- Keep InfluxDB tokens and other credentials in environment variables.
- Do not commit `.env` files or production connection details.
- Rotate any credential that was previously committed, shared, or embedded in source code.

## Limitations

- The producer uses a fixed UTC offset for Eastern Time; a production implementation should use a timezone database to handle daylight-saving changes.
- Market-holiday handling is not included.
- Predictions are experimental and should not be treated as financial advice.

## Disclaimer

This repository is an educational portfolio project. Forecasts can be inaccurate and are not investment recommendations.
