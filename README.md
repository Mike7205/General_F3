# General_F3 – Global Economy Multivariate NN D+10 Forecast Dashboard

Optimized Streamlit dashboard (successor of General_F2).

## Changes vs F2
- Forecast horizon: **10 business days**
- Instruments: Brent Crude (`BZ=F`) instead of WTI, plus US Dollar Index and 10Y Bond
- LLM: **Grok 4.3** via xAI API (`grok-4.3`)
- Prompt updated with:
  - China growth risk (GDP < 5%) → lower oil demand
  - Russian oil production drop scenario (~7.5 mln tons) due to Ukrainian attacks
- Performance: better caching of candidate data, correlation range changes do not force full re-downloads, models keyed by feature set hash
- Cleaner instrument lists on both pages

## Run
```bash
pip install -r requirements.txt
streamlit run Fore3.py
```

Set `XAI_API_KEY` in Streamlit secrets (`.streamlit/secrets.toml`).
