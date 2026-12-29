# GST Invoice OCR Demo — Spec Work for Akshora AI Labs

## What this is
A single-page, self-contained demo of GST invoice document-AI extraction — built as a portfolio hook for Akshora AI Labs' Software Development Intern role.

It simulates the "Deterministic Document & GST AI" service Akshora advertises (99.4% OCR precision, Tally Prime XML / ERP sync): a visitor sees a sample GST invoice parsed into structured data (GSTIN, invoice number, line items, tax totals) with GSTIN checksum validation and a Tally-ready JSON export.

## Why I built it
Akshora pitches applied AI document services but has no public, runnable demo — their `/work` page returns 404 and there's no public repo a prospect can try without booking a call. This closes that gap.

## Deliverable
- **Live link**: https://akshora-gst-ocr-demo.web.app (static, Firebase Hosting — separate site so your portfolio root at kish0re.web.app is untouched)
- **Source**: github.com/codedbykishore/akshora-gst-ocr-demo (pending public repo approval)

## Stack
Vanilla HTML5 + CSS + JavaScript. Static — no backend, no API keys, no secrets, no real user data, no signup. Runs entirely in-browser.

Matches Akshora's advertised frontend/backend surface (Next.js, FastAPI) in intent; kept vanilla for the 2–4 hour spec cap and instant load.

## How to run
Open `index.html` in any browser. No build step, no install.

```
open index.html
```
or serve locally:
```
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What "Parse Invoice" does
Simulates OCR + field extraction latency (~900ms), populates the extraction panel with structured GST data, validates the GSTIN format, and enables a Tally-ready JSON export.

## Next steps with more time
- Real PDF/image upload + client-side OCR (Tesseract.js)
- GSTIN modulo-36 checksum validation (full, not just format)
- Tally Prime XML export (port 9000)
- Multi-language invoice support (Hindi/regional)
- Backend API + private VPC deployment (mirrors Akshora's delivery model)

## Disclaimer
Spec work — not affiliated with or endorsed by Akshora AI Labs. All data is mock/sample. Built by Kishore B (B.Tech AI&ML, Class of May 2027) — https://kish0re.web.app/
