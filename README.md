# 🚌 Bus Dodge

2D top-down endless runner built with **React Native (Expo SDK 58) + Firebase**. Drive a bus on a 3-lane road, tap the left/right half of the screen to change lane, dodge cars and buses. Crash = game over. Score = distance.

## Features
- Firebase **Authentication** (email + password, session persisted with AsyncStorage)
- **Guest mode:** "Play as Guest" creates a guest with a random 12-character **secret code**. The code is turned into a hidden email + password in Firebase Auth, so the guest's scores are tied to the code and can be recovered on any phone with "I have a guest code"
- Firestore **CRUD** on `scores`: Create (auto-save on crash), Read (My Runs + Top 10), Update (edit run note), Delete (remove run)
- Expo Router: Stack (root, auth) + Tabs (Home, Top 10, My Runs, Profile)
- State management: React Context (`AuthContext`, `LoaderContext`, `ScoresContext`) + custom hooks
- Game: Reanimated UI-thread loop, SVG vehicles, 3-2-1-GO countdown (also after Resume), near-miss "+5 m" bonus, level-up every 500 m, crash animation, confetti on a new record
- **Premium polish:** branded icon + splash, glass (blur) cards, count-up numbers, staggered list animations, screen fade/slide transitions, 3D arcade buttons
- **Game feel:** gold coins (trails of 4), close-call **combo** (x2, x3...), floating +1 popups, crash juice (screen shake, slow motion, skid marks, sparks)
- **Audio:** music loop, engine sound that rises in pitch with speed, click / coin / crash sounds (all synthesised WAVs in `assets/sounds`); sound, music and vibration toggles in Settings
- **Favourite + hide toggles** on runs (star / eye), "Favourites" filter and **pagination** in My Runs
- **Profile picture** from camera or gallery (expo-image-picker + expo-image-manipulator, saved as a small data URI in Firestore), shown on the leaderboard podium
- **Leaderboard podium** (gold / silver / bronze), profile stats chart of the last 7 runs, share-your-score button
- First-launch "How to play" slides, Settings screen (sound, vibration), bus skins (yellow / red / blue)
- Forms: inline validation, password strength, "Forgot password" (Firebase reset email), keyboard Next/Done
- Lists: skeleton loaders, illustrated empty states, swipe-to-delete, "YOU" badge and pinned "Your rank"
- Accessibility: 44px+ touch targets, accessibility labels, high-contrast dark theme, friendly error messages

## Project structure (same as tech-hub)
```
app/            routes: index, (auth)/login+register, (dashboard) tabs, game
components/     dashboard tab bar, FormInput, PasswordInput, Skeleton, EmptyState, game/ (Vehicles, Scenery, Confetti)
context/        AuthContext, LoaderContext, ScoresContext, SettingsContext
hooks/          useAuth, useLoader, useScores, useSettings, useSfx
services/       firebaseConfig, authService, scoreService
types/ utils/ constants/
firestore.rules paste into Firebase Console > Firestore > Rules
```

## Audit
See `AUDIT.md` for the full list of checks, fixes and known limitations.

## Setup
1. **Firebase:** the config for project `bus-dodge` is already in `services/firebaseConfig.ts` (use your own project config if you fork this).
2. **Authentication** -> Sign-in method -> enable **Email/Password**.
3. **Firestore Database** -> Create database (production mode) -> **Rules** tab -> paste `firestore.rules` -> Publish.
4. `npm install` then `npx expo start` and scan the QR with **Expo Go**.
5. **APK:** `npm install -g eas-cli`, `eas login`, `eas build -p android --profile production` (produces an APK).

## How the game works (viva notes)
- **Loop:** `useFrameCallback` runs every frame on the UI thread; positions live in shared values so React never re-renders per frame.
- **Spawning:** a pool of 6 recycled vehicle slots; at most 2 lanes blocked so one lane is always free.
- **Collision:** rectangle overlap with a 15% smaller hitbox.
- **Auth:** Firebase Auth; `onAuthStateChanged` in `AuthContext` decides login vs dashboard.
- **Data:** every score has `userId`; services check ownership before update/delete; Firestore rules enforce it on the server.


## Deploy the web version (Vercel)
`vercel.json` is included: import the repo in Vercel (build `npx expo export -p web`, output `dist`).
