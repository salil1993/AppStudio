# AppStudio

A React Native point-of-sale style mobile app for restaurant table ordering: staff sign in against a configurable backend, pick a table, browse menu categories and build a cart.

## Features

- Welcome, server URL setup, login and forgot-password screens
- Table list on the home screen, loaded from the backend (`/User/GetTableList`)
- Menu categories and full menu browsing (`/User/GetCategoriesList`, `/User/GetFullMenuList`)
- Cart with per-item selection and quantity controls
- Settings screen with tab navigation
- Token-based API client (Bearer token) with Redux state management

## Tech stack

- React Native 0.67 / React 17 (JavaScript)
- Redux (`react-redux`, `redux-thunk`)
- `react-native-router-flux` for navigation
- AsyncStorage, NetInfo, `rn-fetch-blob`, `react-native-flash-message`
- Jest, ESLint, Prettier

## Getting started

Prerequisites: Node.js, the [React Native environment setup](https://reactnative.dev/docs/environment-setup) and an Android emulator or device. Only the Android native project is included in this repository.

```bash
git clone https://github.com/salil1993/AppStudio.git
cd AppStudio
npm install
npm start          # Metro bundler
npm run android    # in a second terminal
```

The backend base URL is set in `src/EndPoints.js` (`BASE_URL`, currently a local network address). Point it at your own server before running; the app expects the endpoints listed above plus `/User/AuthenticateUser` for login.

Other scripts: `npm test`, `npm run lint`.

## Project structure

```
src/
  App.js, Router.js      app entry and navigation scenes
  api/                   API client
  Redux/                 actions, reducers, store
  components/
    common/              shared UI (buttons, headers, modals, inputs)
    screens/             Welcome, Login, Forgot, Home, Menu, Categories, Cart, Settings, ...
  theme/                 colors, fonts, images
android/                 native Android project
assets/                  images
```

## Author

Salil Samdarshy - https://github.com/salil1993
