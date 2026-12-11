# JABBED-IT

**Your shots. Your progress. Your journey.**

Offline-first, mobile-first GLP-1 companion PWA.

## Deploy to GitHub Pages
This repository includes a GitHub Actions workflow that deploys the static web app to GitHub Pages on every push to `main`.

1. Open repository Settings → Pages.
2. Under Build and deployment, choose **GitHub Actions**.
3. Open Actions and check the Pages workflow.
4. Once deployment succeeds, open the Pages URL in Safari on iPhone and choose Share → Add to Home Screen.

## Included
- Injection journal
- Medication, prescription, pharmacy and collection records
- Doctor appointments
- Food and water log
- Weight and measurements
- Symptom and wellbeing log
- Activity journal with conservative safety notes
- Paste-and-review prescription/email text import
- Local JSON backup and restore
- Appointment calendar export
- Offline app shell via service worker

## Privacy and safety
Data is stored in browser localStorage on this device and is not encrypted or synchronised. Export backups regularly; clearing Safari website data may erase records. Automatic email forwarding, Gmail, pharmacy integrations, Apple Health, AI food recognition, and dependable scheduled iOS reminders require further implementation. The app does not calculate doses or recommend treatment. It is a personal tracking prototype, not a medical device.


## GitHub Pages deployment
Pages source is configured to GitHub Actions. The workflow deploys the static PWA from the repository root.


## Device support
The interface is responsive for:
- iPhone and Android phones: compact layout, bottom tab bar, safe-area padding, large touch targets, and 16px form controls to avoid iOS input zoom.
- iPad and Android tablets: wider forms and four-column quick-action grids.
- Desktop browsers: fixed left navigation, wider centred content and multi-column forms.

Install/use:
- iPhone/iPad: open the published HTTPS site in Safari → Share → Add to Home Screen.
- Android: open in Chrome → Install app / Add to Home screen.
- Desktop: open in a supported browser and use its Install app option when offered.

The app shell is cached for offline launch after the first successful online visit. Local health entries are stored in browser localStorage, not encrypted or synchronised. This is still an early prototype; test on actual iOS, Android, tablet and desktop devices before relying on it for important records.

## Smart Coach
The Coach tab includes on-device pattern checks of logged weight, food, protein/fibre entries and selected symptoms. These are educational hints, not diagnoses or proof of why weight is or is not changing. The offline coach does not send data to a server.

Live generative AI is not connected yet. A backend contract and safety/privacy requirements are in `AI-COACH-BACKEND.md`. A secure HTTPS endpoint and server-side provider secret are required. The consent box is off by default.

## Nutrition guidance
The app offers general food ideas (protein foods, fibre-rich foods, manageable meals) and does not prescribe an individual calorie, protein or exercise target. Personal targets require suitable clinical context and may need a registered dietitian.
