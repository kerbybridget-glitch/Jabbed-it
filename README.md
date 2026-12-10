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
