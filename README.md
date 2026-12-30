# Weekly Grocery Scanner

A standalone, bilingual (English / العربية) grocery budgeting web app.

## Features

- Scan a price tag or receipt photo with the phone camera
- Client-side OCR with Tesseract.js — no server and no API key
- Detects a product name and price, then asks you to confirm or edit before adding
- Manual add, quantity controls, edit, and delete
- Weekly budget with remaining amount and progress bar
- Optional estimated tax percentage
- Product categories
- Saved weekly trips in browser localStorage, with copy-to-cart for a past trip
- English LTR / Arabic RTL toggle that remembers your choice

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

Camera capture works best on a phone over HTTPS (for example, GitHub Pages).

## Notes

OCR can misread prices, especially small or blurry tags. The app always shows a confirmation screen before adding an item. Data stays in the browser on the device where it was entered.
