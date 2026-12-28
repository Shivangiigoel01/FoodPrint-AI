# FoodPrint AI (frontend)

React + Vite + Tailwind dashboard for food demand forecasting, food waste prediction and SHAP explanations.
It starts in **demo mode**: all results are fixed, hand-written samples, not model output.

## Run it
Needs Node.js 18 or newer.

```bash
npm install
cp .env.example .env     # Windows: copy .env.example .env
npm run dev              # http://localhost:5173
npm run build            # production build in dist/
```

## Architecture
```
Pages -> hooks -> services/api.js -> (demo) data/mock.js
                                  -> (live) services/apiClient.js -> Flask
```
```
src/
  config/      api.js (endpoints), features.js (model inputs)
  services/    apiClient.js (fetch, timeout, errors), api.js (one function per endpoint)
  context/     settings, toasts, notifications, prediction history
  hooks/       routing, loading/error state, stored state
  components/  layout, form, cards, Recharts and SHAP charts
  pages/       Dashboard, DemandPrediction, WastePrediction, Explain, Analytics, About, Settings
  utils/       validation, CSV, formatting
backend_example/   Flask starter that loads your saved models
```

## Match your models (do this first)
`src/config/features.js` **assumes** the Kaggle "Food Demand Forecasting" (Genpact) and "Food Wastage" columns.
Compare with `X_train.columns` in each notebook. `name` must equal the column name and `options` must equal the
training categories. Add any engineered inputs your model needs (for example lag features), or build them in Flask.

## Connect Flask
1. Save each model: `joblib.dump(model, "demand_model.pkl")`, and a sample:
   `X_train.sample(200).to_csv("demand_background.csv", index=False)` (same for waste). Put them in `backend_example/`.
2. If you encode or scale outside a sklearn Pipeline, add the same steps to `preprocess()` in `app.py`.
   If you trained on `log1p(target)`, set `log_target: True`.
3. Use the same library versions as in training, then:
   ```bash
   cd backend_example
   pip install -r requirements.txt   # plus xgboost / lightgbm / catboost if your model uses it
   python app.py
   ```
4. In the app: Settings -> Test connection -> untick Demo mode -> Save.

In development, `/api` is proxied to port 5000. In production, set `VITE_API_BASE_URL` before building
and `FRONTEND_ORIGIN` on the Flask server. Live mode never falls back to sample data.
Only load `.pkl` files you created yourself: loading a pickle can run code.

## API formats
The numbers below only show the shape.

Errors, with a 4xx/5xx status: `{ "error": "Missing features: week" }`

`GET /api/health` -> `{ "status": "ok" }`

`POST /api/predict/demand` (body: one key per feature)
```json
{ "predicted_demand": 320, "unit": "orders",
  "suggested_quantity": 336, "interval": { "lower": 290, "upper": 350 }, "confidence": 0.9 }
```
Only `predicted_demand` is required. Send `interval` or `confidence` only if your model really produces it.

`POST /api/predict/waste`
```json
{ "predicted_waste": 24.5, "unit": "units", "quantity": 350, "waste_percentage": 7,
  "risk_category": "Medium", "suggestions": ["Cook in two batches."] }
```
Only `predicted_waste` is required. `risk_category` needs thresholds you define and can justify.
`quantity` must be in the same unit as the prediction.

`POST /api/explain/demand` and `/api/explain/waste`
```json
{ "unit": "orders", "output_space": "raw", "base_value": 262, "prediction": 320,
  "contributions": [ { "feature": "checkout_price", "value": 136.8, "shap": 34 },
                     { "feature": "op_area", "value": 2.0, "shap": 24 } ],
  "global_importance": [ { "feature": "checkout_price", "mean_abs_shap": 40.1 } ],
  "summary": [ { "feature": "checkout_price", "points": [ { "shap": 12.3, "value_norm": 0.8 } ] } ],
  "explanation": "optional sentence", "summary_image": "optional data URL, used if summary is absent" }
```

`GET /api/dashboard`
```json
{ "total_demand": 2300, "estimated_waste": 180, "demand_unit": "orders", "waste_unit": "kg",
  "recommendation": "text", "insights": ["text"],
  "trends": [ { "date": "2026-12-28", "actual": 330, "predicted": 340, "waste": 26 } ],
  "recent": [ { "id": "1", "time": "2026-12-28T11:00:00Z", "type": "demand", "label": "Rice Bowl", "value": "124 orders" } ] }
```

`GET /api/analytics`
```json
{ "demand_unit": "orders", "waste_unit": "kg",
  "records": [ { "date": "2026-12-28", "food": "Rice Bowl", "actual": 120, "predicted": 124, "waste": 9 } ] }
```

## Limits
- The Kaggle datasets are not a live record of your canteen. Dashboard and Analytics need your own logged data.
- No login or database: settings and prediction history stay in the browser.
