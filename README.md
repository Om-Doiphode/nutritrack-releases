# NutriTrack releases

**NutriTrack** is a calorie and nutrition tracker for Android, built around Indian food. This repository holds
only its releases: the installable APKs and the signed `update.json` the app checks for updates.

**[⬇ Download the latest version](https://github.com/Om-Doiphode/nutritrack-releases/releases/latest)**: open the
release and tap `nutritrack-N.apk`.

## Screenshots

| Today | Add food | Progress |
|:---:|:---:|:---:|
| <img src="screenshots/today.png" width="250" alt="Today: calories left with target, exercise and eaten, macros and meals"> | <img src="screenshots/add-food.png" width="250" alt="Add food: search and shortcuts for photo, describe, create food and recipes"> | <img src="screenshots/progress.png" width="250" alt="Progress: current weight, goal progress, trend and BMI"> |
| <img src="screenshots/today-more.png" width="250" alt="Today: meals, water, activity and weight"> | <img src="screenshots/coach.png" width="250" alt="AI coach with ready-made questions"> | <img src="screenshots/progress-more.png" width="250" alt="Progress: calorie averages, maintenance and weight log"> |
| Meals, water, activity, weight | AI coach | Calories, maintenance, weight log |

## What it does
- **Log food fast**: search a built-in Indian food database, snap a photo of a plate, a pack or a nutrition label,
  or just describe a meal by typing or speaking. AI estimates are checked against the database.
- **Clear daily budget**: calories left, with the sum spelled out (target, exercise, eaten), plus protein, carbs,
  fat, fiber, water and activity on one screen.
- **Targets that learn**: starts from the Mifflin–St Jeor formula, then measures your real maintenance from what you
  log and your weight trend (after 8 weeks of logging).
- **Realistic exercise calories**: only half of the burn beyond your usual activity is added back.
- **Progress**: weight trend, goal date estimate, calorie history and averages.
- **AI coach**: ask about food, your targets or your progress; it sees your log and trend.
- **Health Connect**: reads steps, activity and smart-scale weights; saves meals and weight.
- **Backups**: a backup file on the phone, "Save a copy to Google Drive", and Android's own Google backup.
- **Updates itself** from this repository.

## Install
1. On your Android phone (Android 9 or newer), download the latest `nutritrack-N.apk` from
   [Releases](https://github.com/Om-Doiphode/nutritrack-releases/releases/latest).
2. Open it and allow "Install unknown apps" for your browser or Files app when asked.
3. If Google Play Protect asks, choose **Install anyway** (or scan the app).

The AI features need your own free API key (Google Gemini or Groq), added in **Settings → AI**. Everything else
works without one.

## Updates
The app checks this repository when it opens (at most twice a day) and from **Settings → Updates**. The first
update asks once for permission to install; later ones install without a prompt. Your diary and settings are kept.

Every update is verified before it installs:
- `update.json` is signed (ECDSA P-256), and the app only accepts it with the matching key built into the app;
- the APK must match the SHA-256 in `update.json`;
- the APK must be signed with the same certificate as the installed app, with a higher version number.

## Privacy
Your diary stays on your phone. Nothing is sent anywhere except the meals, photos and questions you send to the AI
provider whose key you added, and the update check to GitHub. API keys are stored encrypted and never backed up.

*Nutrition values are estimates. Not medical advice.*
