# SafeNest — Child Safety & Digital Wellbeing

A mobile-first React + TypeScript prototype for the SafeNest hackathon concept. It includes a child-facing safety space, a parent settings dashboard, browser-based voice input, a confirmation-first SOS flow, and a local activity feed.

## Run locally

Requirements: Node.js 18+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. For a production build:

```bash
npm run build
npm run preview
```

## Deploy

This is a Vite static web app and can be deployed to Vercel, Netlify, Cloudflare Pages, or any static hosting provider. Build command: `npm run build`; output directory: `dist`.

## Current prototype behaviour

- Child and parent views are switchable from the left navigation.
- Parent profile, trusted contact, screen-time guide and location preference are saved in browser `localStorage` on the current device.
- Voice input uses the browser Web Speech API when available. The current recognition locale is `en-IN`; recognition support and Hindi/Hinglish performance depend on browser and device. Use the manual SOS button if voice recognition is unavailable.
- The app looks for simple help phrases in English, Hindi and Hinglish and then asks the child to confirm.
- Confirming SOS records a local prototype event and shows a reminder. **It does not call or message anyone.**
- Location check asks the browser for permission and displays a local-only status. It does not transmit coordinates.
- Website categories are preference labels only; they do not technically block content or manage another device.

## Before real-world deployment

This prototype is not an emergency service and must not be relied on for immediate protection. Do not represent simulated actions as real emergency notifications.

A production SafeNest needs, at minimum:

1. A secure backend and database (for example, Supabase or a managed equivalent), authentication, role-based access, parent-child account linking, and audit logs.
2. Verified guardian consent and age-appropriate child privacy, retention, deletion, and data-protection policies.
3. Server-side notification delivery (push/SMS/voice provider) with delivery receipts, retries, abuse prevention and clear failure states.
4. Native Android/iOS implementation for platform-supported parental controls, location sharing and emergency workflows. Browser apps cannot reliably listen for a wake word while closed or locked, and operating systems restrict background microphone access.
5. Independent security review, threat modelling, accessibility testing, child-safety review, and legal review for the jurisdictions where it will operate.
6. Emergency contact verification and a clear fallback to local emergency services. Never silently place calls or infer an emergency solely from noisy audio.

## Privacy and safety design

- Microphone access starts only after the user taps the voice button.
- No continuous or secret audio recording is implemented.
- SOS requires an explicit confirmation.
- No actual emergency call, SMS, push notification, or remote parental control is implemented in this prototype.
- Browser storage is not a secure production data store. Do not enter sensitive real child data in a public demo.

## Project structure

```text
safenest/
├── index.html
├── package.json
├── tsconfig.json
└── src/
    ├── App.tsx
    ├── main.tsx
    └── styles.css
```
