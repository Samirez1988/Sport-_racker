# ApexFit — Scientific Multi-Day Fitness & Nutrition Tracker

A self-contained, offline-ready Progressive Web App (PWA) for multi-day nutrition tracking, protein targets, calorie deficit & expected weight change (in grams & kilograms), and a rotating 60-minute hypertrophy gym split.

## Features

1. **Athlete Profile & Metabolic Baseline:** Calculates Basal Metabolic Rate (Mifflin-St Jeor), daily maintenance baseline (1.35x), BMI, and scientific protein targets (1.6–2.0 g/kg).
2. **Working & Workout Calorie Burn:** Tracks Walking, Running, and Gym sessions with automatic calorie estimation and direct sync from the Gym Program.
3. **Food Entering:** Logs daily food intake synced directly with the Food Database.
4. **Food Database:** Fully customizable database with inline calorie and protein editing plus custom food creation.
5. **Summary & Weight Graph:** Displays daily and cumulative calories eaten, calories burned, expected weight lost/gained in **grams (`g`)** and **kilograms (`kg`)**, protein breakdown, and a 10-day weight projection chart.
6. **60-Min Scientific Rotating Gym Program:** 6-day Push/Pull/Legs hypertrophy rotation with built-in inter-set rest timer, set completion tracking, and exercise form video guides.

## Deploying on GitHub Pages

1. Upload all files in this repository (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`, `.gitignore`) to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Open the published GitHub Pages URL in your browser (or install it as a PWA on mobile/desktop).
