<h1 align="center">🍽️ AppStudio</h1>

<p align="center">
  <strong>A React Native point-of-sale style mobile app for restaurant table ordering:</strong>
  staff sign in against a configurable backend, pick a table, browse menu categories and build a cart.
</p>

<p align="center">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-0.67-61DAFB?logo=react&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=white">
  <img alt="Redux" src="https://img.shields.io/badge/Redux-react--redux_7-764ABC?logo=redux&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white">
</p>

## Features

- Welcome, server URL setup, login and forgot-password screens
- Table list on the home screen, loaded from the backend (`/User/GetTableList`)
- Menu categories and full menu browsing (`/User/GetCategoriesList`, `/User/GetFullMenuList`)
- Cart with per-item selection and quantity controls
- Settings screen with tab navigation
- Token-based API client (Bearer token) with Redux state management

## Tech Stack

| Area | Choice |
| --- | --- |
| Framework | React Native 0.67, React 17 (JavaScript) |
| State | Redux (`react-redux`, `redux-thunk`) |
| Navigation | `react-native-router-flux` |
| Device / networking | AsyncStorage, NetInfo, `rn-fetch-blob`, `react-native-flash-message` |
| Quality | Jest, ESLint, Prettier |

## Getting Started

Prerequisites: Node.js, the [React Native environment setup](https://reactnative.dev/docs/environment-setup) and an Android emulator or device. Only the Android native project is included in this repository.

1. Clone and install:

   ```bash
   git clone https://github.com/salil1993/AppStudio.git
   cd AppStudio
   npm install
   ```

2. Point the app at your backend. The base URL is set in `src/EndPoints.js` (`BASE_URL`, currently a local network address). The app expects the endpoints listed above plus `/User/AuthenticateUser` for login.

3. Start Metro, then run on Android in a second terminal:

   ```bash
   npm start
   npm run android
   ```

Other scripts: `npm test`, `npm run lint`.

## Project Structure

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

---

Built by **[Salil Samdarshy](https://github.com/salil1993)**
