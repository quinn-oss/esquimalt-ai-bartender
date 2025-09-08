# Esquimalt AI Bartender — Difford's Guide Edition
Adds optional outbound suggestions to Difford's Guide (no scraping).

## Enable external suggestions
- In `widget.html`, keep `INCLUDE_EXTERNAL = true`.
- The widget sends `include_external` to the backend.
- The backend builds 1–2 **search links** to Difford's Guide based on the user's query and top matching recipes.
- The model will append a short section:
  **More ideas from Difford’s Guide**
  - Search Difford’s Guide for “...” (link)
  - ...

No external content is copied; only links are shown.

## Steps
1) Deploy backend to Vercel (set `OPENAI_API_KEY`).
2) Paste `widget.html` into Shopify → Custom Liquid and update `BACKEND_URL`.
3) Update `backend/recipes.json` with your full dataset and redeploy.
