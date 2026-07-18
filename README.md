# SmartSpend-AI 💰📊
### AI-Driven 13-Week Cash Flow Forecasting for SME Manufacturers

> Fusing transaction-level fintech data with operational supply-chain signals to predict cash flow — and explain it in plain language a non-finance factory owner can act on.

[![Status](https://img.shields.io/badge/status-in%20development-yellow)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()
[![Made with Python](https://img.shields.io/badge/made%20with-Python-3776AB)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)]()

---

## 📌 The Problem

SME manufacturers rarely fail because of low revenue. They fail because of **cash timing** —
raw material payments come due *before* customer payments land. Existing tools solve only
half the problem:

- Personal/SME finance apps track **spend**, but ignore supply chain reality.
- Supply chain platforms track **operations**, but ignore cash position.

**SmartSpend-AI is the bridge.** It fuses both data streams into a single forecast, and uses
an LLM layer to explain *why* the cash crunch is coming — not just that it is.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔮 **13-week cash flow forecast** | Rolling prediction of inflows/outflows based on transaction history |
| 🏭 **Supply-chain-aware modeling** | Incorporates supplier lead times, PO backlogs, and seasonal demand |
| 🧠 **LLM explanation layer** | Converts model output into plain-language narratives ("Cash dips in week 6 because supplier X's 45-day terms overlap with payroll") |
| 🚨 **Early warning alerts** | Flags projected shortfalls before they happen, not after |
| 📊 **Owner-friendly dashboard** | No finance jargon — built for factory owners, not analysts |

---

## 🧭 Why This Is Different

Most "SmartSpend"-style projects stop at expense tracking and categorization. This project's
core contribution is the **fusion layer** — connecting transaction-level fintech data with
operational supply-chain data, which is a genuine gap in both existing tools and current
research. Nobody merges personal/SME spend tracking with supply chain signals at the
forecasting level; this project does.

---

## 🏗️ System Architecture

```
┌─────────────────────────┐   ┌──────────────────────┐   ┌─────────────────────┐   ┌────────────────────┐
│   Stage 1: Data Inputs   │ → │  Stage 2: Fusion &   │ → │ Stage 3: LLM        │ → │ Stage 4: Output    │
│                          │   │  Forecasting Engine  │   │ Explanation Layer   │   │                    │
│ • Transaction/spend data │   │ Predicts 13-week     │   │ Explains key        │   │ Factory owner      │
│ • Supplier lead times    │   │ cash flow            │   │ drivers in plain    │   │ dashboard with     │
│ • PO backlogs            │   │                      │   │ language            │   │ forecast + alerts  │
│ • Seasonal demand        │   │                      │   │                     │   │                    │
│ • AP/AR schedules        │   │                      │   │                     │   │                    │
└─────────────────────────┘   └──────────────────────┘   └─────────────────────┘   └────────────────────┘
```

*(See `/docs/architecture.png` for the full visual workflow diagram.)*

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Forecasting model | Python, Prophet / LSTM (time-series) |
| Data fusion layer | Pandas, NumPy |
| LLM explanation layer | Anthropic Claude API |
| Backend | FastAPI |
| Frontend / dashboard | React + Recharts |
| Database | PostgreSQL |
| Deployment | Docker, GitHub Actions (CI/CD) |

> Swap in whatever your team actually builds with — this table should always match reality.

---

## 📂 Project Structure

```
SmartSpend-AI/
├── data/
│   ├── raw/                  # Raw transaction & supply chain data
│   └── processed/            # Cleaned, fused datasets
├── models/
│   ├── forecasting/          # Time-series forecasting model
│   └── explanation/          # LLM prompt templates & explanation logic
├── backend/
│   ├── api/                  # FastAPI endpoints
│   └── services/             # Data ingestion, fusion, forecasting services
├── frontend/
│   ├── src/
│   │   ├── components/       # Dashboard UI components
│   │   └── pages/
├── docs/
│   ├── architecture.png      # System workflow diagram
│   └── project-report.docx   # Full project documentation
├── tests/
├── requirements.txt
├── docker-compose.yml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- Node.js 18+
- PostgreSQL 14+

### Installation

```bash
# Clone the repository
git clone https://github.com/DKarthikeya31/SmartSpend-AI.git
cd SmartSpend-AI

# Backend setup
cd backend
pip install -r requirements.txt

# Frontend setup
cd ../frontend
npm install

# Environment variables
cp .env.example .env
# Add your database URL and Claude API key
```

### Running Locally

```bash
# Start backend
cd backend
uvicorn main:app --reload

# Start frontend
cd frontend
npm run dev
```

---

## 📈 How Forecasting Works

1. **Ingest** transaction/spend data alongside supplier lead times, PO backlogs, and seasonal demand.
2. **Fuse** these signals into a unified feature set (cash-in, cash-out, timing lags).
3. **Forecast** a rolling 13-week cash position using a time-series model.
4. **Explain** the forecast drivers via an LLM layer, generating a plain-language narrative.
5. **Alert** the owner if any week dips below a configurable safety threshold.

---

## 🧪 Testing

```bash
pytest tests/
```

Test cases validate forecast accuracy against historical actuals and check that explanation
narratives correctly attribute cash dips to their underlying drivers.

---

## 🗺️ Roadmap

- [ ] Core 13-week forecasting engine
- [ ] LLM explanation layer (v1 prompt templates)
- [ ] Owner dashboard MVP
- [ ] Multi-supplier scenario simulation ("what if supplier X's terms change?")
- [ ] Mobile-friendly alerts
- [ ] Bank/ERP integrations (Tally, QuickBooks, SAP B1)

---

## 🤝 Contributing

Contributions are welcome. Please open an issue before submitting a major pull request to
discuss what you'd like to change.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.

---

## 👤 Author

**D. Karthikeya**
GitHub: [@DKarthikeya31](https://github.com/DKarthikeya31)

---

## 🙏 Acknowledgements

Built on research and industry insight around AI in supply chain forecasting, agentic
anomaly detection, and fintech spend analytics.
