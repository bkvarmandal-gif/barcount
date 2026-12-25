# BarCount — 7'S Sport Bar Inventory Management System

Standalone, zero-dependency, mobile-first web application (optimized for **iPhone Safari & Home Screen**) for counting physical beverage stock across **Beer Garden Fridge**, **Main Bar**, and **Walk-in Chiller**, then exporting an Excel (`.xlsx`) workbook ready to upload directly into [BarStock](https://bkvarmandal-gif.github.io/barstock/).

## What's Included
- **Professional Dark Dashboard:**
  - Total products (`162`), counted (`In Stock` + `Zero Stock` split), remaining, discrepancies, last saved timestamp, and active session status.
  - **Dual Independent Progress Tracking:**
    - **Product completion:** Unique products counted (`X / 162`).
    - **Location completion:** Product-location pairs logged (`Y / 486` across 3 storage areas).
  - **3 Explicit Product States:** `Not counted`, `Zero stock` (confirmed `0`), and `In stock` (`> 0`).
  - Location-wise and category-wise progress cards that jump straight into filtered counting.
- **Inventory Session Management:**
  - Create, edit, complete, archive, review, export, and resume sessions with date/time, supervisor name, status (`In Progress`, `Completed`, `Exported`), and notes.
  - Starting a new session safely archives the current snapshot — previous sessions are never overwritten.
- **Smart Counting Popups (Protected Formulas):**
  - **Spirits / Alcohol:** Full bottles + open bottle ml (`±30 ml` / `±60 ml` / `±10 ml` steps) with live `30 ml` / `60 ml` shot equivalents and draggable bottle graphic.
  - **Wine:** Full bottles + open bottle ml (`±150 ml` glass quick buttons: `0`, `1 gl`, `2 gl`, `3 gl`, `+1 gl`) with live glass equivalents.
  - **Beer Kegs (`540 ml` pint):** Full kegs + open keg gross weight (kg) with automatic empty-keg tare subtraction (`20L: −6 kg`, `30L: −9 kg`, `50L: −13 kg`), multi-keg support (`+ 2nd Keg`), inline under-tare warnings, and live `540 ml` pint equivalents.
  - **Beer Bottle Auto-Record Calculator:** Quick Count (`Btls × Rows` + `+24`/`+12`/`+6`/`+10` box stackers + `1–10` loose taps, e.g., `4×5 + 3×24 + 8 = 100`) and Keypad (`× / +`) powered by a safe recursive-descent arithmetic parser (zero `eval()` / `Function()`).
  - **All 162 active items** available in all 3 locations with auto-saving in-popup location switcher, **Recently Counted** strip, inline **Undo**, and duplicate-count alerts.
- **Advanced Review & BarStock-Ready `.xlsx` Export:**
  - Search, category filter, location filter, and status pills (`All`, `Missing`, `Counted`, `Zero Stock`, `Warnings`).
  - Read-only discrepancy & validation warnings (over/under system stock, under-tare/heavier-than-full keg weights, open ml > 3× bottle size, negative/invalid entries, unusual highs, possible duplicates across locations). Warnings never auto-modify stock values.
  - Responsive mobile review cards (zero horizontal table scrolling on phones) + desktop 6-column comparison table + final Pre-Export Checklist.
  - **Sheet 1 (`Closing Count`):** Exact `Product No | Product Description | Closing Lvl. Qty` format for zero-prompt BarStock upload (preserving text codes like `BEER` and exact spaces).
  - **Sheet 2 (`Zone Audit`):** Full 3-location breakdown, `Servings Equiv.`, calculator expressions, system stock, and variance vs system.
- **Offline Backup & Data Recovery:**
  - Automatic `localStorage` saving with live save status and error detection.
  - Manual **Save Now**, downloadable **`.json` backup**, and validated **Restore from Backup** with preview summary and confirmation before overwriting.
- **iPhone-First Experience:**
  - `touch-action: manipulation` (disables double-tap zoom while preserving pinch-to-zoom), safe-area insets (Dynamic Island / Home Indicator / landscape), numeric keypads, `Add to Home Screen` icon & manifest.
  - iOS Taptic Engine haptics (iOS 17.4+) / Android vibration + low-latency Web Audio tones with independent toggles and test buttons in **Setup**.

## Important BarStock Setting
In **BarStock (Tab 1)**, set the standard **Pint** pour size to **`540 ml`** (default is `568 ml`). `30 ml` single, `60 ml` double, and `150 ml` wine glass match BarCount out of the box.

## Deployment (GitHub Pages)
Push to the `main` branch of `bkvarmandal-gif/barcount`. GitHub Pages builds automatically from `main` / `/`:
- **Live App:** https://bkvarmandal-gif.github.io/barcount/
- **Repository:** https://github.com/bkvarmandal-gif/barcount
