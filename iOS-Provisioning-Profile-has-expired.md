# Symptom

https://expo.dev/accounts/tai2/projects/voice-post/workflows/019af184-d122-7981-a805-422e6c636242

```
Resolved "preview" environment for the build. Learn more: https://docs.expo.dev/eas/environment-variables/#setting-the-environment-for-your-builds
Environment variables with visibility "Plain text" and "Sensitive" loaded from the "preview" environment on EAS: EXPO_PUBLIC_DROPBOX_CLIENT_ID, EXPO_PUBLIC_SENTRY_DSN, MAESTRO_SKIP_DROPBOX.
✔ Using remote iOS credentials (Expo server)
Distribution Certificate is not validated for non-interactive builds.
Provisioning Profile has expired.
Failed to set up credentials.
Provisioning profile is not configured correctly. Run this command again in interactive mode.
Error: build:internal command failed.
npx -y eas-cli@latest-eas-build build:internal --platform ios --profile preview exited with non-zero code: 1
```

<img width="1129" height="778" alt="image" src="https://github.com/user-attachments/assets/f839cac6-d9e3-40b3-924e-e4ba46e94e0b" />

On the Expo dashboard:

<img width="1165" height="663" alt="image" src="https://github.com/user-attachments/assets/1a545bd6-948e-4a40-b3ed-a71c16e476a4" />

# Resolution

* [Trigger builds from CI](https://docs.expo.dev/build/building-on-ci/)
* [App credentials](https://docs.expo.dev/app-signing/app-credentials/)

Run:

```
eas build --platform ios # refreshes the "App Store" credentials
eas build --platform ios --profile preview # refreshes the "Ad-hoc" credentials
```