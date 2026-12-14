# Security Log Analyzer v2 (`SEC_LOG // ANALYZER V2`)

A lightweight, bilingual (Arabic/English) web-based security log inspector for analyzing network, firewall, web server, and intrusion detection logs (`Firewall`, `IDS`, `SSH`, `Nginx`, `Syslog`).

## Key Features
- **Flexible Log Input:** Upload `.log`, `.txt`, or `.csv` files via drag-and-drop or file picker, paste raw logs directly, or load a built-in sample log for instant testing.
- **Automated Threat Classification:** Categorizes log entries into `CRITICAL`, `HIGH`, `MEDIUM`, and `INFO` severity levels based on common attack signatures (SSH brute-force, port scans, SQL injection probes, and unauthorized access attempts).
- **Source IP Intelligence:** Automatically extracts and ranks the most frequent IP addresses appearing in the log stream.
- **Interactive Filtering & Search:** Switch between Full Analysis, Threats Only, and Quick Summary modes, filter logs by severity level, and search by IP address or keyword.
- **Report Export:** Copy the assessment summary to the clipboard or download it as a `.txt` report.
- **Dual Execution Mode:** Works standalone in the browser (client-side) or connected to an optional Python FastAPI backend.

## Project Structure
```text
security-log-analyzer/
├── index.html      # Complete frontend UI, styling, and client-side log analysis engine
├── server.py       # Optional FastAPI backend API for server-side log processing
└── README.md       # Project documentation
```

## Quick Start (GitHub Pages — Standalone Frontend)
1. Place `index.html` and `README.md` in the root directory (`/`) of your GitHub repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select the `main` branch and `/(root)` folder, then click **Save**.
5. Once deployed, open the published GitHub Pages URL to use the analyzer directly in your browser.

## Optional Backend Setup (FastAPI)
If you want to process logs on a backend server or integrate external threat intelligence APIs:

1. Install the required Python packages:
   ```bash
   pip install fastapi uvicorn pydantic
   ```
2. Start the FastAPI server:
   ```bash
   uvicorn server:app --host 0.0.0.0 --port 8000 --reload
   ```
3. Update `API_BASE_URL` inside `index.html` to point to your backend address (e.g., `http://127.0.0.1:8000` for local testing or your deployed server URL).

## Security Best Practices
- **Never expose API keys in frontend files:** Store any third-party API keys or credentials in backend environment variables (`.env`), never inside `index.html`.
- **Restrict CORS in production:** Update `allow_origins` in `server.py` from `["*"]` to your specific GitHub Pages domain before deploying publicly.
- **Sanitize sensitive logs:** Remove confidential tokens or internal credentials before uploading production logs to public environments.
