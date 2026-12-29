# Spec-Work Plan — Akshora AI Labs

**Company**: Akshora AI Labs  
**Website**: https://akshoraailabs.com/  
**Location**: Sector 62, Noida, Uttar Pradesh, India  
**Size**: 2–10 employees (2 visible on LinkedIn)  
**Founded**: 2026  
**Role they're hiring**: Software Development Intern (posted 15 Dec 2026, apply by 13 Feb 2027, ₹8k–18k/mo, remote/on-site)

## The Gap

Akshora AI Labs pitches applied AI engineering services — GST invoice OCR (99.4% precision), WhatsApp voice agents, edge computer vision, private VPC RAG — but a visitor to their site cannot see any of it in action:
- Their `/work` page returns 404
- No public GitHub org or repo with runnable code
- Blog is text-only (63 guides, no interactive demo)
- No self-serve demo a prospect can try without booking a call

This is the gap: **no public, runnable demo of their AI document/vision stack**.

## The Deliverable

A single-page, self-contained **GST Invoice OCR / Document AI demo** — a Next.js static page where a visitor can see how an invoice is parsed into structured GST data (GSTIN, invoice number, line items, tax totals) and exported as Tally-ready output. Mock/sample data only (no real user data, no backend secrets, no API keys). Self-contained frontend, one file deployable stack.

This directly mirrors their "Deterministic Document & GST AI" service page.

## The Exact Link I'll Ship

`https://kish0re.web.app/akshora-spec/` — plus a public GitHub repo with the source.

## One-Sentence Pitch

"I built a live GST invoice OCR demo showing exactly the document-AI output Akshora promises clients — no signup, instant, runs in-browser."

## Stack (matches theirs)

Next.js + TypeScript + Tailwind (their site uses Next.js; their backend is FastAPI/Python). Static HTML fallback if Next.js build is too heavy for the cap.

## Effort Cap

Max 2–4 hours. One page, mock data, no backend, no auth, no real user data.

---

**Awaiting your approval before building.** Reply "approved" or suggest changes.
