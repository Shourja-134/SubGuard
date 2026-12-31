# SubGuard (Subscription-Trap Firewall)

> **Status:** Step 0 scaffold only. See [PROJECT_STATUS.md](PROJECT_STATUS.md) for current progress.

SubGuard scans an uploaded CSV of transactions (`date`, `merchant`, `amount`, `payment_type`) to warn about recurring charges, price hikes, free-trial traps, and suspicious recurring jumps. It only warns—it does **not** block payments and has **no** real bank or UPI integration. All data used is synthetic.

## Setup (Virtual Environment)

### Windows (PowerShell)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

### macOS / Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

## Run the backend (Step 0)

```bash
python -m backend.app
```

Check the health route:

```bash
curl http://127.0.0.1:5000/health
```

## Project Layout

```text
SubGuard/
├── README.md                  # What it is, how to run, limitations
├── PROJECT_STATUS.md          # Done / In progress / Blocked
├── requirements.txt
├── .env.example               # No real secrets committed
├── .gitignore                 # .venv, *.db, __pycache__, .env
├── LICENSE                    # MIT License
├── config/
│   └── settings.yaml          # Thresholds, gap windows, essential keywords (stub)
├── data/
│   ├── sample/                # Demo CSVs (clean, messy, edge cases)
│   └── answer_key/            # Expected labels for planted cases
├── scripts/                   # Data generation & evaluation scripts (upcoming)
├── backend/
│   ├── app.py                 # Flask entry point + /health route
│   ├── db.py                  # SQLite connection + schema setup (stub)
│   ├── routes/                # upload, analyze, subscriptions, whitelist (stub)
│   ├── services/              # CSV validation, saving results (stub)
│   └── engine/                # Detection core (no Flask, no DB imports)
│       ├── normalize.py       # Clean merchant names (stub)
│       ├── recurrence.py      # Gap and regularity checks (stub)
│       ├── price_hike.py      # Price hike checks (stub)
│       ├── trial_trap.py      # Trial trap checks (stub)
│       ├── essentials.py      # Whitelist logic (stub)
│       └── pipeline.py        # Runs all rules, returns labels + reasons (stub)
├── frontend/                  # Plain HTML/CSS/JS + Chart.js UI (upcoming)
│   └── static/
│       ├── css/
│       └── js/
├── tests/                     # Pytest test suite (upcoming)
│   └── fixtures/
└── docs/                      # Architecture, limitations, demo script, screenshots
    └── screenshots/
```

## Limitations

- Works only on uploaded CSV files (synthetic data only).
- Does **not** connect to real bank or UPI accounts.
- Only warns—does **not** block or cancel payments.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
