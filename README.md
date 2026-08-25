# Eco-Sentinelle AI Mobile App

Repository for tracking mobile app versions and releases.

## Available Releases

| Version | Release Date | Notes |
|---------|-------------|-------|
| v1.0.0 | - | Initial release |

## How to Publish a Release

1. Build the Android APK locally:
   ```bash
   cd mobile
   npm run build:android:apk:local
   ```

2. Create a GitHub Release:
   ```bash
   gh release create v1.0.0 "build-1787641820877.apk#Eco-Sentinelle-v1.0.0.apk" \
     --title "Eco-Sentinelle AI v1.0.0" \
     --notes "Release v1.0.0 of Eco-Sentinelle AI Mobile App (Android APK)"
   ```

3. Upload the APK as a release asset.

## Version Tracking

Update the table above each time a new version is released. Add the release date and release notes describing new features, bug fixes, or changes.