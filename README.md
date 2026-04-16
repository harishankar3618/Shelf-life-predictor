# DemandIQ 📦

**Demand forecasting and stock planning for products with varying shelf lives.**

DemandIQ is a full-stack web application that lets businesses upload their sales, product, and weather data to predict future demand and generate an optimized stock plan — helping minimize waste and avoid stockouts.

---

## ✨ Features

- **Data Upload** — Drag and drop or browse to upload sales, product, and weather data in CSV format.
- **Demand Forecasting** — Generate ML-powered demand predictions for selected products over a specified period, visualized with interactive charts.
- **Stock Planning** — Produce optimized stock plans that balance supply with forecasted demand while accounting for shelf life.
- **Analytics Dashboard** — Get a comprehensive overview of your product data, including category distribution, data quality metrics, and schema summaries.

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| [React](https://react.dev/) | UI framework |
| [Vite](https://vitejs.dev/) | Build tool & dev server |
| [Tailwind CSS](https://tailwindcss.com/) | Utility-first styling |
| [Recharts](https://recharts.org/) | Interactive data charts |
| [Axios](https://axios-http.com/) | HTTP client |
| [Framer Motion](https://www.framer.com/motion/) | Animations & transitions |

### Backend
| Technology | Purpose |
|---|---|
| [Flask](https://flask.palletsprojects.com/) | Python web framework |
| [Pandas](https://pandas.pydata.org/) | Data manipulation & analysis |
| [XGBoost](https://xgboost.readthedocs.io/) | Demand forecasting model |
| [scikit-learn](https://scikit-learn.org/) | Data preprocessing utilities |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Node.js 16+

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/demandiq.git
cd demandiq
```

### 2. Run the Backend

```bash
cd shelf-life-demand-predictor/server
```

Create and activate a virtual environment:

```bash
# macOS/Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
.\venv\Scripts\activate
```

Install dependencies and start the server:

```bash
pip install -r requirements.txt
python app.py
```

The Flask server will be running at **http://localhost:5000**.

### 3. Run the Frontend

Open a new terminal:

```bash
cd shelf-life-demand-predictor/client
npm install
npm run dev
```

The React app will be running at **http://localhost:3000**.

> The frontend is pre-configured to proxy API requests to the backend on port 5000.

---

## 🧠 How It Works

1. **Upload** your historical sales, product, and weather CSV files via the Upload page.
2. **Forecast** — The backend trains an XGBoost regression model on your data and predicts future demand.
3. **Plan** — The `StockOptimizer` engine uses the forecast alongside shelf-life and service-level parameters to recommend optimal stock quantities.
4. **Analyze** — Explore your data quality, product categories, and schema on the Analytics dashboard.

---

## 📁 Project Structure

```
demandiq/
├── shelf-life-demand-predictor/
│   ├── client/          # React + Vite frontend
│   │   ├── src/
│   │   └── package.json
│   └── server/          # Flask backend
│       ├── app.py
│       └── requirements.txt
```

---

