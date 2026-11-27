# GEO-SASS
URL to IP
PROJECT_DIR = "geotrace-saas"

REQUIREMENTS_TXT = """fastapi
uvicorn
geoip2
dnspython
pydantic
stripe
python-multipart
resend
"""

PROCFILE = """web: uvicorn main:app --host 0.0.0.0 --port $PORT
"""

GITIGNORE = """__pycache__/
*.db
.env
"""

MAIN_PY = '''import os
import asyncio
import sqlite3
import secrets
import csv
import io
from urllib.parse import urlparse
from typing import List, Optional

import dns.asyncresolver
import geoip2.database
import stripe
import resend
from fastapi import FastAPI, HTTPException, Header, Depends, Request, UploadFile, File
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import FileResponse
from pydantic import BaseModel

app = FastAPI(title="GeoTrace Pro SaaS")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

# --- 1. SECURE ENVIRONMENT VARIABLES ---
stripe.api_key = os.getenv("STRIPE_SECRET_KEY", "sk_test_placeholder")
STRIPE_WEBHOOK_SECRET = os.getenv("STRIPE_WEBHOOK_SECRET", "whsec_placeholder")
YOUR_DOMAIN = os.getenv("YOUR_DOMAIN", "http://127.0.0.1:8000")

resend.api_key = os.getenv("RESEND_API_KEY", "")
SENDER_EMAIL = os.getenv("SENDER_EMAIL", "onboarding@resend.dev")

# --- 2. PERSISTENT VOLUME PATH FOR DATABASE ---
DATA_DIR = os.getenv("DATA_DIR", ".")
os.makedirs(DATA_DIR, exist_ok=True)
DB_PATH = os.path.join(DATA_DIR, "saas_users.db")

# --- 3. LOAD MAXMIND DATABASES ---
CITY_READER = geoip2.database.Reader("GeoLite2-City.mmdb")
ASN_READER = geoip2.database.Reader("GeoLite2-ASN.mmdb")

def init_db():
    conn = sqlite3.connect(DB_PATH)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS api_keys (
            api_key TEXT PRIMARY KEY,
            email TEXT,
            tier TEXT,
            credits INTEGER
        )
    """)
    conn.execute(
        "INSERT OR IGNORE INTO api_keys VALUES (?, ?, ?, ?)",
        ("corp_test_12345", "demo@company.com", "enterprise", 5000)
    )
    conn.commit()
    conn.close()

init_db()

class SingleRequest(BaseModel):
    url: str

class BulkRequest(BaseModel):
    urls: List[str]

@app.get("/")
async def serve_home():
    return FileResponse("index.html")

def extract_domain(raw_url: str) -> str:
    raw_url = raw_url.strip()
    if not raw_url.startswith(("http://", "https://")):
        raw_url = "http://" + raw_url
    return urlparse(raw_url).hostname or ""

def send_api_key_email(to_email: str, api_key: str, credits: int, tier: str):
    if not resend.api_key or not to_email or to_email == "unknown":
        print(f"Email skipped (missing RESEND_API_KEY or customer email). Key: {api_key}")
        return

    try:
        resend.Emails.send({
            "from": SENDER_EMAIL,
            "to": [to_email],
            "subject": f"Your GeoTrace Pro API Key ({credits:,} Credits)",
            "html": f"""
                <div style="font-family: sans-serif; max-width: 600px; margin: auto; color: #1f2937;">
                    <h2>Thank you for your GeoTrace Pro purchase!</h2>
                    <p>Your <strong>{tier.capitalize()}</strong> package with <strong>{credits:,} URL lookup credits</strong> is ready to use.</p>
                    <div style="background: #f3f4f6; padding: 16px; border-radius: 8px; margin: 20px 0;">
                        <p style="margin: 0 0 8px; font-size: 13px; color: #6b7280;">Your Corporate API Key:</p>
                        <code style="font-size: 18px; font-weight: bold; color: #111827;">{api_key}</code>
                    </div>
                    <p><strong>How to use it:</strong></p>
                    <ol>
                        <li>Visit <a href="{YOUR_DOMAIN}">{YOUR_DOMAIN}</a></li>
                        <li>Click the <strong>Corporate Bulk Stack / CSV</strong> tab</li>
                        <li>Paste your API key above and upload your CSV or URL list</li>
                    </ol>
                    <p style="font-size: 12px; color: #6b7280;">Keep this email safe as your receipt and key backup.</p>
                </div>
            """
        })
        print(f"API Key email successfully sent to {to_email}")
    except Exception as e:
        print(f"Failed to send email via Resend: {e}")

async def trace_single_url(raw_url: str) -> dict:
    domain = extract_domain(raw_url)
    if not domain:
        return {"url": raw_url, "status": "error", "message": "Invalid URL"}

    try:
        answers = await dns.asyncresolver.resolve(domain, "A")
        ip_address = answers[0].to_text()

        geo = CITY_READER.city(ip_address)
       
        try:
            asn = ASN_READER.asn(ip_address)
            isp_org = asn.autonomous_system_organization
            asn_num = f"AS{asn.autonomous_system_number}"
        except Exception:
            isp_org = "Unknown"
            asn_num = "N/A"

        return {
            "url": raw_url,
            "domain": domain,
            "ip": ip_address,
            "isp_host": f"{isp_org} ({asn_num})",
            "city": geo.city.name or "N/A",
            "region": geo.subdivisions.most_specific.name or "N/A",
            "country": geo.country.name or "N/A",
            "latitude": geo.location.latitude,
            "longitude": geo.location.longitude,
            "status": "success",
        }
    except Exception as e:
        return {"url": raw_url, "domain": domain, "status": "error", "message": str(e)}

def verify_corporate_key(x_api_key: Optional[str] = Header(None)):
    if not x_api_key:
        raise HTTPException(status_code=401, detail="Missing X-API-Key header.")
   
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute("SELECT credits FROM api_keys WHERE api_key = ?", (x_api_key,))
    row = cur.fetchone()
    conn.close()

    if not row:
        raise HTTPException(status_code=401, detail="Invalid Corporate API Key.")
    if row[0] <= 0:
        raise HTTPException(status_code=402, detail="Zero credits remaining. Please purchase a top-up.")
    return x_api_key

def deduct_credits(api_key: str, amount: int) -> int:
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute("SELECT credits FROM api_keys WHERE api_key = ?", (api_key,))
    current_credits = cur.fetchone()[0]
   
    if current_credits < amount:
        conn.close()
        raise HTTPException(status_code=402, detail=f"Insufficient credits. Need {amount}, have {current_credits}.")
   
    new_balance = current_credits - amount
    cur.execute("UPDATE api_keys SET credits = ? WHERE api_key = ?", (new_balance, api_key))
    conn.commit()
    conn.close()
    return new_balance

@app.post("/api/v1/lookup/single")
async def single_lookup(payload: SingleRequest):
    return await trace_single_url(payload.url)

@app.post("/api/v1/lookup/bulk")
async def bulk_lookup(payload: BulkRequest, api_key: str = Depends(verify_corporate_key)):
    urls = [u for u in payload.urls if u.strip()]
    if not urls or len(urls) > 2500:
        raise HTTPException(status_code=400, detail="Provide between 1 and 2,500 URLs.")

    remaining = deduct_credits(api_key, len(urls))
    results = await asyncio.gather(*(trace_single_url(u) for u in urls))
    return {"batch_size": len(urls), "remaining_credits": remaining, "results": results}

@app.post("/api/v1/lookup/upload-csv")
async def upload_csv_lookup(file: UploadFile = File(...), api_key: str = Depends(verify_corporate_key)):
    if not file.filename.endswith(".csv"):
        raise HTTPException(status_code=400, detail="Only .csv files are supported.")
   
    content = (await file.read()).decode("utf-8", errors="ignore")
    reader = csv.reader(io.StringIO(content))
   
    urls = []
    for row in reader:
        if row and row[0].strip() and row[0].strip().lower() != "url":
            urls.append(row[0].strip())

    if not urls or len(urls) > 2500:
        raise HTTPException(status_code=400, detail="CSV must contain between 1 and 2,500 URLs.")

    remaining = deduct_credits(api_key, len(urls))
    results = await asyncio.gather(*(trace_single_url(u) for u in urls))
    return {"batch_size": len(urls), "remaining_credits": remaining, "results": results}

@app.post("/api/v1/billing/create-checkout")
async def create_checkout_session(tier: str = "pro"):
    plans = {
        "pro": {"name": "Pro Pack (5,000 URL Credits)", "amount": 2900, "credits": 5000},
        "enterprise": {"name": "Corporate Stack (50,000 URL Credits)", "amount": 14900, "credits": 50000},
    }
    selected = plans.get(tier, plans["pro"])

    session = stripe.checkout.Session.create(
        payment_method_types=["card"],
        line_items=[{
            "price_data": {
                "currency": "usd",
                "product_data": {"name": selected["name"]},
                "unit_amount": selected["amount"],
            },
            "quantity": 1,
        }],
        mode="payment",
        metadata={"credits": str(selected["credits"]), "tier": tier},
        success_url=f"{YOUR_DOMAIN}/?payment=success",
        cancel_url=f"{YOUR_DOMAIN}/?payment=cancelled",
    )
    return {"checkout_url": session.url}

@app.post("/api/v1/billing/webhook")
async def stripe_webhook(request: Request):
    payload = await request.body()
    sig_header = request.headers.get("stripe-signature")

    try:
        event = stripe.Webhook.construct_event(payload, sig_header, STRIPE_WEBHOOK_SECRET)
    except Exception:
        raise HTTPException(status_code=400, detail="Invalid Stripe signature")

    if event["type"] == "checkout.session.completed":
        session = event["data"]["object"]
        customer_email = session.get("customer_details", {}).get("email", "unknown")
        credits_purchased = int(session["metadata"].get("credits", 5000))
        tier = session["metadata"].get("tier", "pro")

        new_api_key = f"corp_live_{secrets.token_hex(12)}"
        conn = sqlite3.connect(DB_PATH)
        conn.execute(
            "INSERT INTO api_keys VALUES (?, ?, ?, ?)",
Use code with caution.
(new_api_key, customer_email, tier, credits_purchased)
)
conn.commit()
conn.close()
send_api_key_email(customer_email, new_api_key, credits_purchased, tier)
return {"status": "received"}
'''
INDEX_HTML = '''




GeoTrace Pro — Enterprise URL & Server Intelligence

body { font-family: system-ui, -apple-system, sans-serif; max-width: 1000px; margin: 40px auto; padding: 0 20px; color: #1f2937; background: #fcfcfd; }
.header { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 15px; margin-bottom: 24px; }
.card { background: white; border: 1px solid #e5e7eb; border-radius: 10px; padding: 24px; margin-bottom: 24px; box-shadow: 0 1px 3px rgba(0,0,0,0.05); }
.tabs { display: flex; gap: 10px; margin-bottom: 20px; }
button { background: #2563eb; color: white; border: none; padding: 10px 18px; border-radius: 6px; cursor: pointer; font-weight: 600; transition: opacity 0.15s; }
button:hover { opacity: 0.9; }
button.secondary { background: #e5e7eb; color: #374151; }
button.buy { background: #059669; }
input[type="text"], textarea { width: 100%; padding: 10px; margin: 8px 0 16px; border: 1px solid #d1d5db; border-radius: 6px; box-sizing: border-box; font-family: inherit; }
.drop-zone { border: 2px dashed #9ca3af; border-radius: 8px; padding: 20px; text-align: center; margin-bottom: 16px; background: #f9fafb; }
.table-wrap { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; margin-top: 12px; font-size: 13px; background: white; }
th, td { border-bottom: 1px solid #e5e7eb; padding: 12px 10px; text-align: left; }
th { background: #f9fafb; font-weight: 600; }
.banner { background: #ecfdf5; border: 1px solid #10b981; color: #065f46; padding: 14px; border-radius: 8px; margin-bottom: 20px; }
.footer { margin-top: 40px; padding-top: 16px; border-top: 1px solid #e5e7eb; font-size: 12px; color: #6b7280; text-align: center; }
.footer a { color: #2563eb; text-decoration: none; }
.hidden { display: none; }


Payment Successful! Your new Corporate API Key has been emailed to your inbox. Check your spam folder if it does not arrive within 1 minute.
GeoTrace Pro
Origin IP, Cloud/CDN Detection & Server Geolocation


Buy 5k Credits ($29)
Buy 50k Credits ($149)

Single URL (Free)
Corporate Bulk Stack / CSV
Single URL Lookup

Trace Server
Corporate Bulk Stack
Corporate API Key
Option A: Upload CSV Spreadsheet (URLs in Column A)



Upload & Process CSV
Option B: Paste URL Stack (One per line, up to 2,500)
Process Pasted Stack
Export Results to CSV
Trace Results

Domain IP Address Cloud / ISP Host (ASN) City Region Country Coordinates

This product includes GeoLite2 data created by MaxMind, available from maxmind.com.
const API_BASE = "/api/v1";
let latestResults = [];
if (window.location.search.includes("payment=success")) {
document.getElementById("paymentBanner").classList.remove("hidden");
}
function switchMode(mode) {
document.getElementById('singlePanel').classList.toggle('hidden', mode !== 'single');
document.getElementById('bulkPanel').classList.toggle('hidden', mode !== 'bulk');
document.getElementById('tabSingle').classList.toggle('secondary', mode !== 'single');
document.getElementById('tabBulk').classList.toggle('secondary', mode !== 'bulk');
}
async function buyCredits(tier) {
const res = await fetch(${API_BASE}/billing/create-checkout?tier=${tier}, { method: 'POST' });
const data = await res.json();
if (data.checkout_url) window.location.href = data.checkout_url;
}
async function runSingle() {
const url = document.getElementById('singleUrl').value.trim();
if (!url) return;
const res = await fetch(${API_BASE}/lookup/single, {
method: 'POST',
headers: { 'Content-Type': 'application/json' },
body: JSON.stringify({ url })
});
latestResults = [await res.json()];
renderTable(latestResults);
}
async function runBulk() {
const apiKey = document.getElementById('apiKey').value.trim();
const urls = document.getElementById('bulkUrls').value.split('\n').map(u => u.trim()).filter(Boolean);
if (!urls.length) return;
const res = await fetch(${API_BASE}/lookup/bulk, {
method: 'POST',
headers: { 'Content-Type': 'application/json', 'X-API-Key': apiKey },
body: JSON.stringify({ urls })
});
handleBulkResponse(res);
}
async function runCSV() {
const apiKey = document.getElementById('apiKey').value.trim();
const fileInput = document.getElementById('csvFile');
if (!fileInput.files.length) return alert("Please select a .csv file first.");
const formData = new FormData();
formData.append("file", fileInput.files[0]);
const res = await fetch(${API_BASE}/lookup/upload-csv, {
method: 'POST',
headers: { 'X-API-Key': apiKey },
body: formData
});
handleBulkResponse(res);
}
async function handleBulkResponse(res) {
if (!res.ok) {
const err = await res.json();
return alert("Error: " + err.detail);
}
const data = await res.json();
latestResults = data.results;
renderTable(latestResults);
alert(Processed ${data.batch_size} URLs. Remaining credits: ${data.remaining_credits});
}
function renderTable(rows) {
const tbody = document.getElementById('resultsBody');
tbody.innerHTML = '';
rows.forEach(r => {
const tr = document.createElement('tr');
if (r.status === 'error') {
tr.innerHTML = <td>${r.url}</td><td colspan="6" style="color:#dc2626;">${r.message}</td>;
} else {
tr.innerHTML = `
${r.domain}
${r.ip}
${r.isp_host}
${r.city}
${r.region}
${r.country}
\({r.latitude}, \){r.longitude}
`;
}
tbody.appendChild(tr);
});
document.getElementById('resultsContainer').classList.remove('hidden');
}
function exportCSV() {
if (!latestResults.length) return;
const headers = ["URL,Domain,IP,ISP_Host,City,Region,Country,Latitude,Longitude"];
const lines = latestResults.map(r =>
"${r.url}","${r.domain || ''}","${r.ip || ''}","${r.isp_host || ''}","${r.city || ''}","${r.region || ''}","${r.country || ''}","${r.latitude || ''}","${r.longitude || ''}"
);
const blob = new Blob([headers.concat(lines).join('\n')], { type: 'text/csv' });
const a = document.createElement('a');
a.href = URL.createObjectURL(blob);
a.download = 'geotrace_enterprise_export.csv';
a.click();
}



'''
def build_project():
os.makedirs(PROJECT_DIR, exist_ok=True)
files = {
"requirements.txt": REQUIREMENTS_TXT,
"Procfile": PROCFILE,
".gitignore": GITIGNORE,
"main.py": MAIN_PY,
"index.html": INDEX_HTML,
}
for filename, content in files.items():
filepath = os.path.join(PROJECT_DIR, filename)
with open(filepath, "w", encoding="utf-8") as f:
f.write(content)
print(f"Created: {filepath}")
print("\n--- Complete Setup Finished! ---")
print("Next steps:")
print(f"1. Move into the folder:   cd {PROJECT_DIR}")
print("2. Install libraries:      pip install -r requirements.txt")
print("3. Add MaxMind DBs:        Place GeoLite2-City.mmdb and GeoLite2-ASN.mmdb inside this folder.")
print("4. Test locally:           uvicorn main:app --reload")
if name == "main":
build_project()
