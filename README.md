# DrHelp Native (Expo)

React Native app for Android and iOS using the existing Node.js server APIs.

## Setup

1. Install dependencies

```
cd native
npm i
```

2. Configure API URL and MSG91 (optional if using mobile SDK later)

- Edit `app.json` → `expo.extra.apiUrl` to your server URL (e.g. http://10.0.2.2:5000 for Android emulator)

3. Run

```
npm run start
npm run android   # or
npm run ios
```

## Notes

- Uses server endpoints under `/server` for auth and OTP flows
- Screens: Login (password or OTP via server), Register (OTP via server), Forgot Password, Home
- You can extend with MSG91 RN SDK (`@msg91comm/sendotp-react-native`) to enable invisible OTP later.
