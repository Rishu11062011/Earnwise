# EarnWise

Expo Android + web starter. Includes business idea cards, gross-profit calculator, editable business-plan template, and a local sales/expense tracker.

## Build with GitHub Actions
Merge the `earnwise/` folder and `.github/workflows/earnwise-build.yml` into your repository root. Open Actions → **Build EarnWise Android APK and Web** → Run workflow. Download `earnwise-android-apk` and `earnwise-web-build` from the completed run.

## Local preview
```bash
cd earnwise
npm install
npx expo start
```

The tracker stores entries locally and does not sync. The planner uses a built-in template, not cloud AI. Business costs are rough examples, not quotes or guaranteed earnings. Test the APK on your Android device before release.
