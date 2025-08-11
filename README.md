[Uploading README_DEPLOY.md…]()
[README.md](https://github.com/user-attachments/files/21717858/README.md)

# Hidden-Value Property Finder (MVP)

Quick-start scaffold: FastAPI backend + simple React frontend (Vite). Uses sample data for Dane County, WI–style properties.

## 1) Backend (FastAPI)

```bash
cd server
./run.sh
# API at http://localhost:8000
# Examples:
#   http://localhost:8000/api/search?min_score=0.05&limit=50
#   http://localhost:8000/api/search?zip=53704&max_price=350000&min_score=0.05
#   http://localhost:8000/api/property/prop-001
```

### Config
Edit `ASSUMPTIONS` in `server/main.py` for down %, rate, term, opex, etc.
Adjust formulas in `server/scoring.py` as needed.

## 2) Frontend (Vite + React)

```bash
cd web
npm install
npm run dev
# App at http://localhost:5173 (expects API on http://localhost:8000)
```

## 3) What’s Included
- **Deal Score** = 0.45 * Underpricing + 0.35 * Yield + 0.20 * Value-Add
- PITI calculation (principal+interest+taxes+insurance+HOA)
- Sample dataset (`server/data/properties.json`)
- Simple search filters (ZIP, max price, min score)

## 4) Next Steps
- Hook to licensed data vendor (MLS/AVM/rents) for your pilot metro.
- Add comps & rent comps pages; PDF generator (e.g., `weasyprint`).
- Persist users/saved searches with Postgres; add alerts via cron.
- Confidence intervals + error bounds on AVM/ARV and rent estimates.
- Terms/disclaimer to limit liability (decision support only).

## License
For internal evaluation only. Replace with your preferred license.
