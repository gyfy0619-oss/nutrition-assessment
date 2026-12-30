# nutrition-assessment[readme.md](https://github.com/user-attachments/files/37008152/readme.md)
# Pre-Nutrition-Plan Health & Nutrition Self-Assessment

A pure frontend, zero-backend, zero-CDN web application for systematically screening overall health status, potential nutrient deficiencies, and priority medical checkup items before starting a nutrition plan. *(Note: The app interface is in Simplified Chinese.)*

**Live Demo (PWA / Offline-Capable):** <https://gyfy0619-oss.github.io/nutrition-assessment/>

## Key Features

| Module | Description |
| :--- | :--- |
| **5 Dimensions · 34 Sections** | Includes 2 interactive screening tools (checkup checklist & GI endoscopy screener) and 32 scored assessment scales totaling 501 items. Pick any module freely. |
| **Smart Symptom Matcher & Targeted Queue** | Built-in local lexicon with 74 colloquial Chinese symptom concepts, 20 quick tags, and 8 clinical red-flag/verification rules. Enter symptoms to match relevant scales and launch a targeted follow-up queue. |
| **Basic Profile & Demographic Filtering** | Optional 10-second profile (sex, age group, life stage) automatically hides or skips inapplicable scales and items to reduce unnecessary questions. |
| **Cross-Scale Linking & Calculators** | Section 1 highlights recommended checkup items based on risk results; Section 8 (intestinal permeability) pulls scores from Section 2 (stress) and Section 4 (gut); Section 13 includes a built-in HOMA-IR calculator. |
| **Comprehensive Report & Retake History** | Generates a risk dashboard, charts, and prioritized action suggestions. Supports print/PDF export, Markdown export, JSON backup/restore, and retake snapshot comparisons. |
| **True Offline & PWA Support** | Zero external fonts or CDN requests. Installable on mobile home screens and fully functional without an internet connection. |

## Mobile Installation (Recommended)

This app is configured as a Progressive Web App (PWA) for full-screen, offline-ready use:

- **iPhone / iPad (Safari):** Open the [live app](https://gyfy0619-oss.github.io/nutrition-assessment/) in Safari → tap the **Share** button → select **Add to Home Screen**.
- **Android (Chrome / Edge):** Open the live app and tap the install prompt, or open the browser menu and select **Install app / Add to Home Screen**.

## Privacy & Data Safety

- **No Cloud Uploads:** All profile details, symptom descriptions, assessment answers, and reports run strictly in your browser and are stored locally in `localStorage`. Nothing is sent to any server.
- **Full Data Control:** Export a JSON backup anytime from the report page to transfer devices or archive results, or clear all local records in one click.

## Tech Stack

- **Framework:** React 19 + TypeScript 5 + Vite 6
- **UI & Motion:** Tailwind CSS 3 + Framer Motion 12 + Lucide React
- **Data Visualization:** Recharts 2
- **Offline Packaging:** `vite-plugin-pwa` (Workbox precaching) + `vite-plugin-singlefile` (single-file offline build)

## Disclaimer

This application is intended solely for personal health and nutrition self-screening and educational reference before starting a nutrition plan. **It does not constitute medical diagnosis, clinical treatment, or professional prescription.** If results indicate medium or high risk, symptoms persist or worsen, or any clinical red-flag alert is triggered, please consult a licensed physician or registered dietitian.
