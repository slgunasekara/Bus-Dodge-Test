# Bus Dodge: project audit

Checks run: `tsc --noEmit`, `expo lint`, `expo-doctor`, Android + Web bundle export, `expo prebuild` (Android manifest / permissions),
a browser run of every screen and the full play loop (0 runtime errors), unit tests of the helper functions, and a simulation of the traffic spawner.

## What the app is
A normal game: a player registers (or plays as a guest), drives, and the **name + score** of every run is saved to Firestore and shown on the leaderboard.
There is no admin or moderation: every player can only touch their own runs.

## Problems found and fixed
| Area | Problem | Fix |
|------|---------|-----|
| Security | A player could edit any field of their own score (raise it, or change `userId`). | Rules: you can change ONLY `note` / `favorite` / `hidden` of your own run; a new run may only contain the known fields; score <= 100000, coins <= 5000, name <= 40 chars. |
| Privacy | E-mails of all players were readable by every logged-in player. | No `users` collection any more. Only `publicProfiles` (name + picture) is shared. |
| Data | After logout + login as someone else, the previous player's runs / best score stayed in memory. | `ScoresContext` clears itself when the user changes. |
| Navigation | Race right after login: the dashboard could bounce back to the login page. | `RequireAuth` / `index` wait while Firebase knows the user but the context does not yet. |
| UX | New players skipped the "How to play" slides. | Login / register go through `index`, which shows the slides once. |
| Auth | A guest account could be created without its secret code being saved. | The code is stored first. |
| Android crash | `expo-crypto` 58 has no Android native module (`Cannot find native module 'ExpoCrypto'`), which broke the whole app. | Removed; own `utils/random.ts` + unbiased code generation. |
| Web | `Alert.alert` does nothing in a browser. | `utils/dialog.ts` uses `window.confirm` on the web. |
| Web visual | Road turned green in the browser (two SVG gradients with the same id). | Unique ids (`useId`) + a solid road colour underneath. |
| Android | Back button silently left the game. | Back now pauses while driving. |
| Android | Microphone permission was requested by two plugins. | Removed (checked with a prebuild). |
| Compatibility | Project was SDK 54, the phone's Expo Go is SDK 58. | Upgraded to Expo SDK 58 (React Native 0.88, React 19.3). |
| Validation | A very long display name would make score saving fail. | Name inputs limited to 30 characters. |
| Dependencies | 18 npm audit problems; unused packages and files. | `npm audit fix` (18 -> 7, the rest need breaking upgrades and are not used on the phone); unused packages removed. |

## Found on a real phone (could not show up in the browser) and fixed
| Area | Problem | Fix |
|------|---------|-----|
| Game crash (Android) | `[Worklets] Tried to synchronously call a Remote Function. Called "laneX" on the UI Runtime`: the game loop runs on the UI thread and called a normal JS function. In a browser everything runs on one thread, so only a phone shows it. | `laneX` is now a worklet. Every worklet in the project was then listed with the variables it captures: no other plain function is captured. |
| Tab bar (Android) | Tapping **Top 10** (or any tab): `Cannot read property 'navigate' of undefined`. expo-router 58 no longer passes `navigation` to a custom tab bar. | The tab bar navigates with the router. All 4 tabs tested. |
| Road (Android) | Road/scenery covered only the lower half of the screen, the rest was dark. | One container (two tiles inside) that always overlaps the screen, tiles overlap by 2px, grass colour underneath. Tested at 4 screen sizes x 10 scroll positions: 0 gap pixels. |
| Layout (Android) | Content went behind the phone's navigation bar (tab bar text, "Register" link). Android apps are edge-to-edge since SDK 55. | Tab bar and every screen add the bottom safe-area inset. |

## Verified OK
- Traffic spawner: 25 minutes simulated at each of levels 1-10: 0 moments where all 3 lanes were blocked at the bus.
- All screens, play, crash, pause / resume, play again: 0 runtime errors in a browser run.
- `expo prebuild --platform android` succeeds: app id `com.praveen.busdodge`, all assets exist, every Expo package matches SDK 58.

## Known limitations (honest list)
- Scores are written by the app itself (no backend), so a determined cheater can still fake a score.
- Leaderboard ranks the best 200 runs only; a player outside them sees "not ranked yet".
- Guest codes use `Math.random` mixed with the clock on phones: fine for a game guest code, not for real passwords.
- Yellow warnings about `SafeAreaView` / `ImageBackground` come from libraries (expo-router / react-navigation), not from this app.
- Firestore rules cannot be tested here (no emulator): after publishing, test once with a normal account.
- Audio, haptics, swipe-to-delete and performance need a real phone to judge.
- The grey gear button at the top right is Expo Go's own developer-menu button: it is not part of the app and does not exist in the APK.
