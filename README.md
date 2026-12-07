# Student Buddy — Mobile App

**English** · [Español](README.es.md)

**Student Buddy** is an Android-first study app: paste a topic, read a simple AI-generated explanation, take a 5-question multiple-choice quiz, and review your history and grades. Built with Expo and React Native. The API lives in [BackendStudentBuddy](https://github.com/Dage10/BackendStudentBuddy).

## Download APK
Try Student Buddy on your Android device:
[Download APK](https://drive.google.com/drive/folders/1diT5K60Yppi5LTLNGEF3HpW372JCMUoz?usp=sharing)

## Screenshots

<p align="center">
  <a href="screenshots/landing.jpg"><img src="screenshots/landing.jpg" width="160" alt="Landing screen"></a>
  <a href="screenshots/Home.jpg"><img src="screenshots/Home.jpg" width="160" alt="Home screen"></a>
  <a href="screenshots/SignIn.jpg"><img src="screenshots/SignIn.jpg" width="160" alt="Sign-in screen"></a>
  <a href="screenshots/SignIn_Error.jpg"><img src="screenshots/SignIn_Error.jpg" width="160" alt="Sign-in error"></a><br>
  <a href="screenshots/SignUp.jpg"><img src="screenshots/SignUp.jpg" width="160" alt="Sign-up screen"></a>
  <a href="screenshots/SignUp_Error.jpg"><img src="screenshots/SignUp_Error.jpg" width="160" alt="Sign-up error"></a>
  <a href="screenshots/Study.jpg"><img src="screenshots/Study.jpg" width="160" alt="Study screen"></a>
  <a href="screenshots/History.jpg"><img src="screenshots/History.jpg" width="160" alt="History screen"></a><br>
  <a href="screenshots/History_No_Sessions.jpg"><img src="screenshots/History_No_Sessions.jpg" width="160" alt="Empty history"></a>
  <a href="screenshots/HistoryDetail.jpg"><img src="screenshots/HistoryDetail.jpg" width="160" alt="History detail"></a>
  <a href="screenshots/History_Detail_Completed_Quiz.jpg"><img src="screenshots/History_Detail_Completed_Quiz.jpg" width="160" alt="Completed quiz detail"></a>
  <a href="screenshots/History_Finished_Quiz.jpg"><img src="screenshots/History_Finished_Quiz.jpg" width="160" alt="Finished quiz"></a><br>
  <a href="screenshots/Quiz_Correct_Answer.jpg"><img src="screenshots/Quiz_Correct_Answer.jpg" width="160" alt="Correct answer"></a>
  <a href="screenshots/Quiz_Wrong_Answer.jpg"><img src="screenshots/Quiz_Wrong_Answer.jpg" width="160" alt="Wrong answer"></a>
  <a href="screenshots/QuizResult.jpg"><img src="screenshots/QuizResult.jpg" width="160" alt="Quiz result"></a>
  <a href="screenshots/DeleteAccount.jpg"><img src="screenshots/DeleteAccount.jpg" width="160" alt="Delete account"></a><br>
  <a href="screenshots/DeleteAccount_Incorrect_password.jpg"><img src="screenshots/DeleteAccount_Incorrect_password.jpg" width="160" alt="Incorrect password while deleting account"></a>
</p>

## Features

- Sign up, sign in and sign out, with the session kept on the device.
- Study screen: paste a topic (up to 2000 characters) and get an explanation.
- Quiz one question at a time. The correct answer is revealed by the server only after you answer, and each question can be answered once.
- History with dates and grades; reopen a session or continue an unfinished quiz.
- Delete your account and all your data, confirmed with your password.

## Tech stack

| Area | Choice |
|---|---|
| Framework | Expo SDK 58, React Native 0.88, React 19, TypeScript |
| Navigation | Expo Router (file-based, `Stack.Protected` for private screens) |
| Session storage | `expo-secure-store` (Keychain / Keystore) |
| UI | React Native core components, `expo-linear-gradient`, `react-native-svg`, `react-native-safe-area-context` |
| Build | EAS Build (Android APK) |

## Architecture

```
src/
├── app/                       screens and routes only
│   ├── _layout.tsx            root layout: SessionProvider and route protection
│   ├── index.tsx              landing (Sign In / Sign Up)
│   ├── (auth)/                login and register (share AuthForm)
│   ├── (tabs)/                home, study, history (signed-in users only)
│   ├── quiz/[id].tsx          quiz and results
│   ├── history-detail/[id].tsx
│   └── delete-account.tsx
├── components/                reusable UI (AuthForm, Button, Card, Screen, icons)
├── constants/layout.ts
└── lib/
    ├── api.ts                 one request() function, error messages, API calls
    └── session.tsx            session state backed by SecureStore
```

Screens render the UI, `lib/` talks to the server and stores the session, and `components/` holds reusable pieces. The server is the source of truth for validation, grading and permissions; the app never computes anything a user could tamper with.

## Getting started

### Prerequisites

- Node.js (current LTS) and npm
- [Expo Go](https://expo.dev/go) on your phone, or an Android emulator
- The backend running locally or deployed (see its README)

### Install and run

```bash
npm ci
```

Create a `.env` file (git-ignored):

```bash
EXPO_PUBLIC_API_URL=http://<your-computer-LAN-IP>:3001
```

Use your computer's local network IP, not `localhost`: on a phone, `localhost` is the phone itself. Phone and computer must be on the same Wi-Fi.

```bash
npx expo start
```

Scan the QR code with Expo Go. Check that dependencies match the SDK with `npx expo-doctor`, and fix mismatches with `npx expo install --fix`.

### Environment variables

| Variable | Description |
|---|---|
| `EXPO_PUBLIC_API_URL` | Base URL of the backend. Everything prefixed with `EXPO_PUBLIC_` is embedded in the app and visible to anyone, so **never put secrets here**. Use `https://` in production |

## Build the Android APK

```bash
npm install -g eas-cli
eas login
eas build --platform android --profile production
```

- The `production` profile in `eas.json` builds an **APK** (`buildType: "apk"`) instead of an AAB, so you can install it directly.
- Make `EXPO_PUBLIC_API_URL` available to the build (as an EAS environment variable) and set it to the public `https://` backend URL. A release APK does not allow plain `http://`.
- Download the APK from the EAS build page and install it on your phone.

## Security

- The session token is stored only in `expo-secure-store`; password fields are masked.
- The app contains no backend credentials. The API URL and client-side configuration, including the EAS project ID, are public.
- No `console.log` of tokens, passwords or user text.
- Private screens are protected with `Stack.Protected`. This is a UI convenience, not security: the server checks every request.
- Any `401` with a token signs the user out in one place (`lib/api.ts`).
- Server errors are never shown; the app maps status codes to its own messages.
- The study screen warns that the text is sent to Google (Gemini).
- Dependencies are kept aligned with the Expo SDK and checked with `npm audit`.

## Privacy

- Your topic text is sent to the backend, which sends it to Google's Gemini API to generate the quiz. On the free tier, Google may use it to improve its products.
- Your account and study data are stored on the backend (Neon Postgres). Go to **History → Delete account** to remove your account, sessions and quiz results.
- Logging out removes the token from your device but does not revoke it on the server; it expires after 7 days.

## Known limitations

- Android is the tested platform; iOS and web are not tested.
- The backend runs on a free tier: the first request after a period of inactivity can take a while.
- Pressing "Finish" with unanswered questions counts them as wrong.
- There are no automated tests in the app; security tests live in the backend.

## License

This project is licensed under the [MIT License](LICENSE).
