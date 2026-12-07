# <p align="center"><img src="assets/banner.svg" alt="Signal - AI-Powered Stock Trend Prediction Terminal" width="100%"></p>

<p align="center"><img src="assets/tagline.svg" alt="Signal rotating tagline" width="75%"></p>

<p align="center">
  <a href="https://stock-next.vercel.app"><img alt="Live Demo" src="https://img.shields.io/badge/LIVE_DEMO-05070A?style=for-the-badge&logo=vercel&logoColor=C9A227"></a>
  <img alt="Vercel" src="https://img.shields.io/badge/VERCEL-05070A?style=for-the-badge&logo=vercel&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/REACT_18-111820?style=for-the-badge&logo=react&logoColor=61DAFB">
  <img alt="TypeScript" src="https://img.shields.io/badge/TYPESCRIPT_5-111820?style=for-the-badge&logo=typescript&logoColor=3178C6">
  <img alt="Vite" src="https://img.shields.io/badge/VITE_5-111820?style=for-the-badge&logo=vite&logoColor=646CFF">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/TAILWIND_CSS_3-111820?style=for-the-badge&logo=tailwindcss&logoColor=38B2AC">
  <img alt="FastAPI" src="https://img.shields.io/badge/FASTAPI-111820?style=for-the-badge&logo=fastapi&logoColor=009688">
  <img alt="Python" src="https://img.shields.io/badge/PYTHON_3.11-111820?style=for-the-badge&logo=python&logoColor=3776AB">
  <img alt="TensorFlow" src="https://img.shields.io/badge/TENSORFLOW-111820?style=for-the-badge&logo=tensorflow&logoColor=FF6F00">
  <img alt="Docker" src="https://img.shields.io/badge/DOCKER-111820?style=for-the-badge&logo=docker&logoColor=2496ED">
  <img alt="Free tier friendly" src="https://img.shields.io/badge/FREE-TIER_FRIENDLY-111820?style=for-the-badge&logo=render&logoColor=4F9D69">
</p>

<p align="center">
  <a href="https://stock-next.vercel.app">Live Demo</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#getting-started">Getting Started</a> ·
  <a href="#api-reference">API</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Demo

<p align="center">
  <a href="https://stock-next.vercel.app"><strong>Open the live demo</strong></a>
</p>

<p align="center"><em>Demo GIF and screenshots were not present in the workspace, so no broken image links are shown.</em></p>

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## About

Signal turns a selected ticker into a readable next-session trend forecast. It combines an LSTM price model with moving averages, RSI, MACD, and volume signals, then presents the result beside plain-English evidence instead of hiding everything behind a single number. The interface is built for investors and developers who want a compact, visual way to inspect both market context and model output.

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Features

| LIVE mode | PREDICT mode |
|---|---|
| TradingView chart for the selected ticker | Next-session trend forecast |
| BSE/Indian and NASDAQ/US symbol mapping | Confidence gauge and percentage change |
| Live mode defaults to on during NSE regular hours, 09:15–15:30 IST on weekdays | “Why This Reading” breakdown for RSI, MACD, moving averages, and volume |
| | 90-point historical chart with MA100 and MA200 overlays and a quick-stats strip |

- Animated ticker tape, glassmorphism UI, and an ambient terminal grid
- Animated candlestick preloader and reduced-motion support
- Manual LIVE/PREDICT mode switching
- Ticker search suggestions for Indian and US symbols
- Responsive React layout
- Cached backend predictions for six hours

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Architecture

```mermaid
flowchart LR
    U[Browser] --> R[React on Vercel]
    R -->|GET /api/predict/{ticker}| F[FastAPI]
    F --> D[yfinance data pipeline]
    D --> I[MA, RSI, MACD, volume indicators]
    I --> M[LSTM inference]
    M --> C[Trend, confidence, and signal reconciliation]
    C --> F
    F -->|PredictionResult JSON| R
```

```mermaid
sequenceDiagram
    actor User
    participant UI as React UI
    participant API as FastAPI
    participant Data as yfinance
    participant Model as LSTM

    User->>UI: Enter ticker
    UI->>API: GET /api/predict/{ticker}
    API->>API: Check 6-hour cache
    API->>Data: Fetch one-year history
    Data-->>API: OHLCV dataframe
    API->>API: Compute MA100, MA200, RSI, MACD, volume change
    API->>Model: Infer next-session close
    Model-->>API: Predicted price and confidence
    API->>API: Derive trend and reconcile signal-weight majority
    API-->>UI: ticker, prices, trend, confidence, history, signals, stats
    UI-->>User: Render chart and reading
```

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Tech stack

| Area | Technology | Use |
|---|---|---|
| Frontend | React 18.3.1 | Component UI |
| Frontend | TypeScript 5.5.3 | Typed application code |
| Frontend | Vite 5.3.1 | Development server and build |
| Frontend | Tailwind CSS 3.4.4 | Styling and design tokens |
| Frontend | Framer Motion 11.3.0 | Mode transitions and animations |
| Frontend | Recharts 2.12.7 | Historical price and moving-average chart |
| Backend | FastAPI | Prediction and health HTTP API |
| Backend | Pydantic | Request/response schemas |
| Backend | Python 3.11 | Docker runtime |
| ML | TensorFlow CPU and Keras 3.15.0 | Two-layer LSTM inference |
| ML | scikit-learn | MinMaxScaler preprocessing |
| Data | yfinance | Market history and company information |
| Data | pandas and NumPy | Dataframes and numerical indicators |
| Deployment | Docker | Backend container |
| Deployment | Vercel | Frontend hosting |

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Design system

Signal uses a **Bloomberg terminal meets glassmorphism** direction: dense terminal typography, dark translucent surfaces, and restrained market-status color.

| Token | Hex | Preview |
|---|---|---|
| Ink | `#0B0F14` | ![Ink](https://img.shields.io/badge/-0B0F14-0B0F14?style=flat-square) |
| Paper | `#EDE6D6` | ![Paper](https://img.shields.io/badge/-EDE6D6-EDE6D6?style=flat-square) |
| Brass | `#C9A227` | ![Brass](https://img.shields.io/badge/-C9A227-C9A227?style=flat-square) |
| Sage | `#4F9D69` | ![Sage](https://img.shields.io/badge/-4F9D69-4F9D69?style=flat-square) |
| Rust | `#C1554B` | ![Rust](https://img.shields.io/badge/-C1554B-C1554B?style=flat-square) |

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Project structure

<details>
<summary>Repository tree</summary>

```text
STOCK_NEXT/
├── backend/
│   ├── app/
│   │   ├── main.py        # FastAPI routes, response schemas, cache, and reconciliation
│   │   ├── data.py        # yfinance history and technical indicators
│   │   └── model.py       # LSTM training/inference and signal derivation
│   ├── models/            # Saved ticker .keras models and scaler .pkl files
│   ├── Dockerfile         # Python 3.11 backend container
│   └── requirements.txt   # Backend dependencies
├── stock-predictor-frontend/
│   └── stock-predictor-frontend/
│       ├── src/
│       │   ├── components/ # Live chart, prediction, navigation, and UI components
│       │   ├── services/api.ts # Backend API integration and mock-mode switch
│       │   ├── utils/marketHours.ts # NSE market-hours default-mode logic
│       │   └── types.ts   # Prediction response types
│       ├── public/        # Video and image background assets
│       ├── package.json
│       └── vite.config.ts
└── assets/                # README banner, tagline, divider, and demo images
```

</details>

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Getting started

### Prerequisites

- Python 3.11
- Node.js and npm
- Internet access for yfinance market data

### Backend

```bash
git clone https://github.com/CoderxRaghav/STOCK_NEXT.git
cd STOCK_NEXT/backend

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
# source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

The API runs at `http://localhost:8000`. The Dockerfile exposes port `8000` and starts the same FastAPI module:

```bash
cd backend
docker build -t signal-backend .
docker run --rm -p 8000:8000 signal-backend
```

### Frontend

```bash
cd stock-predictor-frontend/stock-predictor-frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

The frontend integration is in `src/services/api.ts`:

- `USE_MOCK = false` uses the FastAPI API.
- Set `USE_MOCK = true` to enable the built-in seeded demo response.
- `VITE_API_BASE_URL` overrides the API origin.
- The default API origin is `http://localhost:8000`.

```bash
# Optional frontend environment variable
VITE_API_BASE_URL=http://localhost:8000
```

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## API reference

### `GET /health`

Returns backend availability.

```json
{"status":"ok"}
```

### `GET /api/predict/{ticker}`

Accepts a symbol such as `TCS`, `AAPL`, or `RELIANCE`. Indian names without an exchange suffix are mapped to `.NS` for prediction.

<details>
<summary>Example response shape</summary>

```json
{
  "ticker": "TCS",
  "companyName": "Tata Consultancy Services",
  "currentPrice": 3800.25,
  "predictedPrice": 3842.10,
  "changePct": 1.10,
  "trend": "up",
  "confidence": 82,
  "history": [
    {
      "date": "2026-12-04",
      "actual": 3800.25,
      "predicted": null,
      "ma100": 3765.40,
      "ma200": 3728.15
    },
    {
      "date": "2026-12-07",
      "actual": null,
      "predicted": 3842.10,
      "ma100": 3768.20,
      "ma200": 3730.10
    }
  ],
  "signals": [
    {
      "label": "MACD bullish crossover",
      "weight": 0.70,
      "direction": "up"
    }
  ],
  "stats": {
    "marketCap": "₹14.2T",
    "peRatio": 28.15,
    "weekHigh52": 4120.50,
    "weekLow52": 3050.00,
    "avgVolume": "2.3M"
  },
  "lastUpdated": "2026-12-07T12:18:37.701Z"
}
```

</details>

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Engineering notes

- I kept the prediction badge consistent with the signal breakdown by reconciling bullish and bearish weighted signals with the raw model trend. Conflicting bullish or bearish majorities now adjust the trend and its implied price.
- I mapped supported Indian tickers to BSE symbols in the TradingView widget and handled NSE suffix normalization for backend yfinance lookups. Unsupported live-chart tickers fall back to a clear unavailable state.
- I moved cloud-sensitive market metadata toward `fast_info` before falling back to `Ticker.info`, and added chart-history fallbacks to keep prediction requests resilient to yfinance rate limits.

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Roadmap

- [x] FastAPI prediction endpoint
- [x] Pretrained LSTM models and scalers
- [x] MA100, MA200, RSI, MACD, and volume-change signals
- [x] Live TradingView chart mode
- [x] Automatic NSE-hours mode selection
- [x] Vercel React frontend
- [ ] Backtesting against a buy-and-hold baseline
- [ ] News sentiment signal
- [ ] Accuracy and precision benchmarking
- [ ] Saved watchlists

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

## Disclaimer

> This is an educational project, not financial advice.

## Author

**CoderxRaghav** · Open to opportunities in software and ML engineering.

[LinkedIn](ADD_LINKEDIN_URL) · [Email](mailto:ADD_EMAIL)

<p align="center"><img src="assets/divider.svg" alt="Brass section divider" width="75%"></p>

<p align="center">© 2026 All rights reserved, by Raghav Ventures.</p>
