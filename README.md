# NFPA 10 & OSHA 1910.157 Fire Extinguisher Inspection Templates

Free printable **NFPA 10 (2022)** and **OSHA 29 CFR 1910.157** portable fire extinguisher inspection forms, Excel/CSV inventory logs, and deterministic maintenance/hydrostatic interval references — maintained by [FireTagLog](https://firetaglog.com).

All templates in this repository are free to download, print, modify, and use across commercial facilities, warehouses, offices, and fire-safety service routes.

---

## Included Templates (`templates/`)

| File | Format | Best For |
|---|---|---|
| [`templates/fire-extinguisher-monthly-inspection-checklist.pdf`](templates/fire-extinguisher-monthly-inspection-checklist.pdf) | Printable PDF | Blank 22-row monthly visual inspection sheet (clipboard / binder ready) |
| [`templates/fire-extinguisher-12-month-inspection-log.pdf`](templates/fire-extinguisher-12-month-inspection-log.pdf) | Printable PDF | Jan–Dec annual horizontal fire extinguisher inspection log |
| [`templates/fire-extinguisher-inventory-template.csv`](templates/fire-extinguisher-inventory-template.csv) | RFC-4180 CSV (Excel / Sheets) | Multi-building inventory register with manufacture year, annual, 6-year, and hydrostatic dates |
| [`reference/nfpa-10-intervals.json`](reference/nfpa-10-intervals.json) | JSON | Machine-readable NFPA 10 (2022) 3-year foam, 6-year internal teardown, and 5/12-year hydrostatic interval table |

---

## Monthly Visual Inspection Checklist (NFPA 10 `7.2.2`)

Portable fire extinguishers generally require a visual inspection when initially placed in service and at approximately 30-day intervals:

1. **Accessible & Unobstructed** — In its designated place, visible (or location signage posted), and access is not blocked (`NFPA 10 7.2.2`).
2. **Pressure Gauge & Fullness** — Gauge needle in the operable (green) range, and fullness confirmed by hefting or weighing (gaugeless CO2 units verified by weight) (`NFPA 10 7.2.2`).
3. **Pull Pin & Tamper Seal Intact** — Safety pin seated and tamper indicator unbroken (`NFPA 10 7.2.2`).
4. **Hose, Nozzle & Horn Clear** — No cracks, splits, blockages, or loose fittings (`NFPA 10 7.2.2`).
5. **Cylinder & Nameplate Undamaged** — No obvious physical damage, corrosion, leakage, or illegible nameplate (`NFPA 10 7.2.2`).
6. **Operating Instructions Facing Outward** — Nameplate operating instructions legible and facing outward (`NFPA 10 7.2.2`).

---

## NFPA 10 (2022) Maintenance & Hydrostatic Test Intervals

| Extinguisher / Agent Type | 6-Year Internal Teardown | Hydrostatic Test Interval | Primary Citation / Notes |
|---|---|---|---|
| **ABC Dry Chemical** (Stored-Pressure, Mild Steel / Alum / Brass) | Every 6 years | Every 12 years | NFPA 10 (2022) 7.3.6 & Table 8.3.1 |
| **BC Dry Chemical** (Stored-Pressure, Mild Steel / Alum / Brass) | Every 6 years | Every 12 years | NFPA 10 (2022) 7.3.6 & Table 8.3.1 |
| **Dry Chemical — Stainless-Steel Shell** (Stored-Pressure) | Not required | Every 5 years | NFPA 10 (2022) Table 8.3.1 & OSHA 1910.157 Table L-1 |
| **Nonrechargeable / Disposable Dry Chemical** | Not required | Not required — retire at 12 yrs | NFPA 10 (2022) 7.3.6.2 & OSHA 1910.157(e)(4) |
| **Cartridge-Operated Dry Chemical** | Annual internal exam (no 6-yr) | 12 yrs (mild steel) / 5 yrs (stainless) | NFPA 10 (2022) Table 7.3.3.1 & Table 8.3.1 |
| **Clean Agent** (Halotron / FE-36, Rechargeable) | Every 6 years | Every 12 years | NFPA 10 (2022) 7.3.6 & Table 8.3.1 |
| **Carbon Dioxide (CO2)** | Not required | Every 5 years | NFPA 10 (2022) Table 8.3.1 & OSHA 1910.157 Table L-1 |
| **Pressurized Water / Water Mist** | Not required | Every 5 years | NFPA 10 (2022) Table 8.3.1 (verify antifreeze/loaded-stream rules) |
| **Class K Wet Chemical** (Kitchen) | Not required | Every 5 years | NFPA 10 (2022) Table 8.3.1 |
| **Foam** (AFFF / FFFP / SFFF) | 3-year agent replacement | Every 5 years | NFPA 10 (2022) Table 7.3.3.1, 7.8.1.3 & Table 8.3.1 |

> When a 6-year internal examination coincides with a 12-year hydrostatic test on a stored-pressure dry-chemical or clean-agent unit, the hydrostatic test satisfies the internal maintenance milestone and resets the cycle.

---

## CSV Inventory Schema (`fire-extinguisher-inventory-template.csv`)

The CSV template uses standard RFC-4180 headers compatible with Excel, Google Sheets, and direct import into FireTagLog:

```text
Tag Number,Building,Location,Serial Number,Agent Type,Size,Manufacture Year,Last Monthly,Last Annual,Last 6-Year,Last Hydro
```

Supported `Agent Type` slugs: `abc_dry_chem`, `bc_dry_chem`, `dry_chem_stainless`, `dry_chem_nonrechargeable`, `cartridge_dry_chem`, `clean_agent`, `co2`, `water`, `class_k`, `foam`.

---

## Free Interactive Browser Tools (No Signup Required)

If you need auto-filled PDFs, automatic due-date math, or printable QR tag stickers instead of static spreadsheets:

- **[FireTagLog — Offline PWA Inspection App](https://firetaglog.com)** — Pure-web NFPA 10 & OSHA 1910.157 portable fire extinguisher inspection logbook (free local browser workspace + free cloud sync up to 15 units)
- **[Interactive Monthly Checklist PDF Generator](https://firetaglog.com/free-fire-extinguisher-inspection-checklist/)** — Fill and export a clean NFPA 10 monthly checklist PDF in your browser
- **[12-Month Fire Extinguisher Inspection Log Generator](https://firetaglog.com/fire-extinguisher-inspection-log/)** — Generate a Jan–Dec log PDF with calculated hydrostatic due years
- **[NFPA 10 Hydrostatic Test & 6-Year Calculator](https://firetaglog.com/nfpa-10-hydrostatic-test-calculator/)** — Deterministic 6-year, 3-year foam, and 5/12-year hydro due-date calculator
- **[Avery 5160 & 2"×2" QR Code Tag Sticker Generator](https://firetaglog.com/fire-extinguisher-qr-tag-generator/)** — Generate printable vector QR tag sheets scannable with any phone camera
- **[Blank Printable Inspection Forms](https://firetaglog.com/free-fire-extinguisher-inspection-forms/)** — Direct blank PDF & CSV downloads
- **[NFPA 10 & OSHA 29 CFR 1910.157 Guide](https://firetaglog.com/nfpa-10-inspection-requirements/)** and **[NFPA 10 2026 Edition Changes Explained](https://firetaglog.com/nfpa-10-2026-changes/)**

---

## Regulatory Scope & Disclaimer

These templates and interval tables reference **NFPA 10 (2022 Edition)** and federal **OSHA 29 CFR 1910.157** for U.S. general industry workplaces. States, municipalities, and insurance carriers may adopt earlier or amended editions (such as 2018, 2022, or 2026) via IFC/NFPA 1. These files are provided as a recordkeeping and scheduling reference only — final inspection, licensed maintenance, tag format approval, and regulatory compliance remain the responsibility of your certified technician and local Authority Having Jurisdiction (AHJ).

## License

[MIT License](LICENSE) — free to use, print, and adapt.
