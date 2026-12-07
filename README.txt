TRADE MASTER PRO — Android PWA prototype

CONTENTS
- index.html: app interface
- app.js: indicator calculations, scoring, expiry heuristic, journal
- manifest.webmanifest: install metadata
- sw.js: offline cache

HOW TO USE
1. Host this folder on an HTTPS static host (or run locally using a local web server).
2. Open the HTTPS URL in Chrome on Android.
3. Use Chrome menu > Install app / Add to Home screen.
4. Choose Automated mode and import a CSV with columns open,high,low,close (oldest first), or choose Manual mode and enter the visible latest indicator readings from Pocket Option.
5. Upload/capture a Pocket Option chart image for visual reference.

IMPORTANT LIMITATIONS
- Pocket Option live chart integration is not included.
- No direct trade execution is included.
- Image upload and camera capture are implemented, but AI vision/OCR extraction of chart values is not. The image is shown for reference; use manual values or OHLC CSV for calculations.
- The expiry advisor is a preliminary heuristic, not a validated predictive model. Backtest on the exact asset/timeframe/session and demo trade before relying on it.
- EMA/RSI/MACD/Bollinger calculations are implemented locally. No API key or server is required for these calculations.
