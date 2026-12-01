# FELEG AVIATOR PREDICTOR

A blue/black responsive web dashboard for recording observed multipliers and reviewing historical descriptive statistics.

## Run in Chrome
Open `index.html` in a browser. For installable PWA/offline caching, host the folder on HTTPS (or run a local development server); then use Chrome menu > Install app / Add to Home screen.

## Android APK
This ZIP is a web app project, not a signed APK. To create a distributable APK, wrap the hosted web app using Android Studio (Trusted Web Activity/Bubblewrap) or Capacitor, then build and sign it. An Android SDK/build environment and signing key are required.

## Features
- Add observed multipliers
- Mean, median, maximum and threshold frequency
- Recent-results bar chart and historical distribution
- Local browser storage and CSV export
- Responsive mobile layout

## Important limitation
The app analyzes only entered historical results. It does not access the Aviator game backend, predict or guarantee future rounds, alter outcomes, or hack a betting platform. Past rounds do not establish the probability of the next round.
