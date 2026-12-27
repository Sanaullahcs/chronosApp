# Chronos

A mobile app for running time studies and tracking tasks, built with React Native and Expo.

## Screens

- **Login**
- **Home**
- **Time studies**
- **Tasks** and a tasks table view
- **Notifications**
- **Profile** and **settings**
- **About us** and **privacy policy**

## Stack

- React Native 0.73, Expo SDK 50
- React Navigation (stack and bottom tabs)
- Redux Toolkit for state
- AsyncStorage for local persistence

## Getting started

```bash
npm install
npm start          # Expo dev server
npm run android    # open on Android
npm run ios        # open on iOS
npm run web        # open in the browser
```

## Structure

| Path | Purpose |
|:--|:--|
| `App.js` | App entry point |
| `src/screens` | One folder per screen |
| `src/components` | Shared UI components |
| `src/navigations` | Navigators |
| `src/slices` | Redux Toolkit slices |
| `src/config`, `src/utils`, `src/hooks` | Configuration, helpers and hooks |
| `assets` | Fonts, icons and images |
