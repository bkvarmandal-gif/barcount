# BarCount — 7'S Sport Bar Stock Counter

Standalone, zero-dependency, mobile-first web app (tuned for **iPhone Safari & Home Screen**) to count physical beverage stock across **Beer Garden Fridge**, **Main Bar**, and **Walk-in Chiller**, then export an Excel (`.xlsx`) workbook ready to upload directly into [BarStock](https://bkvarmandal-gif.github.io/barstock/).

## Features
- **All 162 active items preloaded** from `Sports_Bar.xlsx` — every item can be counted in all 3 storage locations with an in-popup location switcher that auto-saves on switch.
- **Smart Bottle Popup:**
  - **Spirits / Alcohol:** Full bottles + open bottle ml with `±30 ml` / `±60 ml` / `±10 ml` steps and live `30 ml` / `60 ml` shot equivalents.
  - **Wine:** Full bottles + open bottle ml with `±150 ml` glass quick buttons (`0`, `1 gl`, `2 gl`, `3 gl`, `+1 gl`) and live glass equivalents.
  - Draggable bottle fill graphic + big thumb-friendly `+`/`−` steppers with press-and-hold repeat.
- **Beer Keg Popup (`540 ml` pint):**
  - Full kegs + open keg gross weight (kg) with automatic empty-keg tare subtraction:
    - **20L:** `−6 kg`
    - **30L:** `−9 kg`
    - **50L:** `−13 kg`
  - Inline under-tare warning, multi-keg support (`+ 2nd Keg`), and live `540 ml` pint equivalents.
- **Beer Bottle Auto-Record Calculator:**
  - **Quick Count:** Enter Rack (`Btls × Rows`) → tap `+24`/`+12`/`+6`/`+10` box buttons (auto-records rack and stacks boxes with `−1` correction) → 1-tap loose bottles `1–10` (e.g., `4×5 + 3×24 + 8 = 100`).
  - **Keypad (`× / +`):** Traditional expression pad sharing the same recorded tape.
- **BarStock-Ready `.xlsx` Export:**
  - **Sheet 1 (`Closing Count`):** Exact `Product No`, `Product Description`, `Closing Lvl. Qty` format for zero-prompt upload to BarStock (preserving text codes like `BEER` and exact spaces).
  - **Sheet 2 (`Zone Audit`):** Full 3-location breakdown, `Servings Equiv.`, calculator expressions, system stock, and difference.
- **iPhone-First Experience:**
  - Prevents accidental double-tap zoom while preserving pinch-to-zoom.
  - Safe-area insets (Dynamic Island / Home Indicator), numeric keypads, `Add to Home Screen` PWA icon & manifest.
  - iOS Taptic Engine haptics (iOS 17.4+) / Android vibration + low-latency Web Audio tones with independent toggles and test buttons in **Setup**.
- **Offline Storage:** Saves automatically to `localStorage` on your device.

## Important BarStock Setting
In **BarStock (Tab 1)**, set the standard **Pint** pour size to **`540 ml`** (default is `568 ml`). `30 ml` single, `60 ml` double, and `150 ml` wine glass match BarCount out of the box.

## Live App
Enable GitHub Pages on `main` / `/`: `https://bkvarmandal-gif.github.io/barcount/`
