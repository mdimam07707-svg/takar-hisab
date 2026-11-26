# Takar Hisab (টাকার হিসাব)

Personal finance, income, expense, loan (ঋণ), and receivable (পাওনা) tracker built with **React**, **TypeScript**, **Vite**, and **Tailwind CSS**. Runs locally in the browser (`localStorage`) with no backend or Firebase required, plus optional Google Drive/Sheets backup and Excel/JSON/TXT export[cite: 7, 9, 10].

## Key Features
- **Hisab & Ledger:** Track income, expenses, loans, and receivables with light & dark themes and Bangla/English typography (`Hind Siliguri`, `Plus Jakarta Sans`, `JetBrains Mono`)[cite: 7, 10].
- **Local-First & PWA Ready:** Stores data locally on the device (`localStorage`) with web manifest and offline/export support[cite: 7, 10].
- **Optional Cloud Backup:** Connect Google Drive & Google Sheets via OAuth (`VITE_GOOGLE_CLIENT_ID`) without Firebase[cite: 6, 10].

## Tech Stack
- React 19, TypeScript, Vite 8, Tailwind CSS v4[cite: 9]
- Lucide React, Motion, SheetJS (`xlsx`)[cite: 9]

## Run Locally
```bash
npm install
cp .env.example .env.local   # optional: set VITE_GOOGLE_CLIENT_ID
npm run dev                  # starts on http://localhost:3000
npm test                     # run logic tests
npm run lint                 # TypeScript type-check
```[cite: 6, 9, 10]

## Build & Deploy
```bash
npm run build                # outputs production files to ./dist
npm run preview              # preview production build locally
```[cite: 9, 10]
- Upload the contents of `dist/` to your web hosting root (`public_html` / `htdocs`) over **HTTPS**[cite: 10].
- Set `VITE_*` environment variables **before** running `npm run build`[cite: 10].

## Optional: Google Drive / Sheets Backup
1. Create a project in **Google Cloud Console** and enable **Google Drive API** and **Google Sheets API**[cite: 6, 10].
2. Configure the **OAuth consent screen** and create a **Web application** OAuth Client ID[cite: 6, 10].
3. Add your origin URLs (e.g., `https://your-domain.com`, `http://localhost:3000`) under **Authorised JavaScript origins**[cite: 6, 10].
4. Add `VITE_GOOGLE_CLIENT_ID="your-client-id"` to `.env.local` and rebuild[cite: 6, 10].

## Notes
- App-lock PIN only prevents casual access; `localStorage` data is not encrypted[cite: 10].
- OAuth access tokens remain in memory only[cite: 10].
