# BodyLog

BodyLog is a Singapore-focused fitness and nutrition web app built for the
Module 8: Problem Solving for IT Professionals project assessment
(BELLS Institute of Higher Learning).

It combines a MyFitnessPal-style food diary with a morning check-in
(sleep, energy, mood), activity tracking and health insights. Generative AI
assists at the interpretation layer: the user describes how they slept or
feel in their own words, the app shows a structured interpretation for the
user to confirm or correct, and deterministic rules stay in control of
safety screening, nutrition calculations and targets.

## Features

- **Diary** — segmented calorie ring (protein red, carbs blue, fat yellow,
  calories teal), macro bars, meal sections, Singapore hawker food list
  (labelled HPB estimates), live Open Food Facts search, custom foods,
  allergy warnings.
- **Check-in** — sleep / energy / mood ratings, sleep and wake times,
  follow-up questions, safety screening first (red flags route to a
  clinician; self-harm indications show Singapore crisis resources),
  food-first suggestions before any supplement option, 14-day experiments.
- **Activity** — exercise logging with detail and calories burnt, source
  app attribution, calorie add-back (None / Half / All).
- **Insights** — weight and body-fat logging, BMI as a number, goal plan
  (target weight; weight loss, weight gain, body recomp or maintenance),
  graphs for weight, BMI, body fat and macros, patterns for mood, energy
  and sleep.
- **Settings** — profile, allergies, medical conditions, goals; connected
  health apps with per-app data-sharing options; MyFitnessPal CSV import;
  download all data as CSV; clearly labelled fake 6-month demo data.

## How to run

Open `index.html` in a browser, or serve this folder with any static host.
No build step or backend is required. Data is stored in the browser's
localStorage.

## Deploy on GitHub Pages

1. Create a new GitHub repository (for example `bodylog`).
2. Upload `index.html` (and this README) to the repository root.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**,
   branch `main`, folder `/ (root)`, then save.
5. After a minute, the app is live at
   `https://<your-username>.github.io/bodylog/`.

## Notes

- Nutrition values for hawker foods are estimates; portions vary.
- Calorie and macro suggestions are general estimates, not medical advice.
- The web version cannot read Apple Health, Garmin or Samsung Health
  directly; connection choices are saved and data is logged against the
  chosen app. Automatic retrieval is designed for the phone version.
- Demo data is fake and clearly labelled; it is not real user data.
- BodyLog does not sell supplements. Food-based suggestions come first;
  any supplement mention is gated behind safety checks.

## Author

Mohamad — Module 8: Problem Solving for IT Professionals.
