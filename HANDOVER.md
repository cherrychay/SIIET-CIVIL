# SIIET CIVIL - real app build plan (Expo + TypeScript + Firebase)

## 1. Accounts and credentials needed (cannot be done without these)
- Firebase project on the Blaze plan (Cloud Functions and phone SMS need billing).
- Google Play Console (US$25 once) and Apple Developer Program (US$99/year).
- Google OAuth client IDs (Android, iOS, web) and a Facebook App ID/secret from Meta for Developers.
- From the college: the college code, the student roster file (roll no, register no, name, year, semester, section, mobile number), the first HOD's details, a privacy policy URL and a support email.

## 2. Project setup
1. `npx create-expo-app siiet-civil -t expo-template-blank-typescript`
2. Add React Native Firebase (`@react-native-firebase/app, auth, firestore, storage, messaging, functions`), `expo-router`, `expo-image-picker`, `expo-video`. React Native Firebase needs a development build (EAS), not Expo Go.
3. `firebase init` (Firestore, Storage, Functions in TypeScript, Emulators). Copy `firebase/*.rules` in.
4. Suggested folders: `app/(auth)`, `app/(student)`, `app/(faculty)`, `app/(hod)`, `app/(dev)`, `src/components`, `src/theme` (colors #080808, #B00020, #FF1744), `src/services`, `functions/src`.
5. Theme: use the same black/crimson tokens and screens as `www/index.html`.

## 3. Roles
Custom claim `role` = `student | faculty | hod | developer`, set only by Cloud Functions. A user with no `role` claim (not yet approved) can read nothing. The Developer account is created once by a script using a service account, with no public sign-up. Only the Developer can change `roles` or `hods`, so an HOD cannot touch Developer permissions.

## 4. Collections
users (public profile), students (restricted academic record), faculty (assigned `subjects[]`), hods, roster (HOD-uploaded), roles, subjects, attendance (id: date_subject_student), classes, recorded_classes, materials (status: pending/published, blocked, createdBy), events (+registrations), notifications/{uid}/items, videos and photos (+comments, likes), follows (id: follower_followed), games, scores, reports, approvals, audit_logs, settings (e.g. link approval on/off, registrations open).

## 5. Student registration and OTP
Firebase Phone Auth, then a function checks the roster:
1. App collects college code, roll no, register no and the student's mobile number.
2. App verifies the number with `signInWithPhoneNumber` (OTP).
3. App calls callable `submitRegistration`. It checks the college code, roll no and register no against `roster`, and that `request.auth.token.phone_number` equals the roster phone. It creates `approvals/{uid}` with status pending.
4. Student sets a password. Roll-number login uses a hidden email `rollno@siietcivil.app` with email/password auth.
5. HOD approves in the app; `approveUser` sets the claim and creates `users` and `students` docs. Notify the student with FCM.
Setup: enable Phone, Email, Google, Facebook providers; add SHA-1 and SHA-256 for Android; add an APNs key for iOS; use Firebase test numbers during development.

## 6. Cloud Functions
`submitRegistration`, `approveUser`, `rejectUser`, `suspendUser`, `setRole` (developer only), `createStaff`, `appointHod` (developer only), `onAttendanceWrite` (audit log + notify), `onContentWrite` (approval flow, auto-publish if approval is off, notify, push), `onLikeWrite` / `onCommentWrite` (counters), `submitScore` (validates score, updates leaderboard), `moderateContent`, `onReportCreate`. All privileged actions write to `audit_logs` through the Admin SDK. Clients cannot write there, which makes it append-only for users. Add a Cloud Logging sink for a copy nobody can edit.

## 7. Feature map from the demo
Faculty link approval, edit/delete/block links, subject assignment, Add subject, HOD add/remove users, comment edit/delete, Reels (videos) and Posts (photos) public to every role, search and trending, events with registration, Settings, developer toggles. Each one maps to a collection above and a rule in `firestore.rules`. Games in the demo: Bridge, Building and Road design simulators (slider-based load tests), Tower Building stacker, Civil Puzzle, Daily Quiz, points, levels, achievements and a leaderboard. In the real app, save scores only through the `submitScore` function. Not in the demo yet: online multiplayer (use Firestore realtime documents per match room), video compression (Cloud Function with ffmpeg or Mux), community pages.

## 8. Testing
- Run `firebase emulators:start`. Write rules tests with `@firebase/rules-unit-testing` for: student cannot write attendance; faculty can only write their assigned subjects; faculty cannot change a link URL; HOD cannot write `roles` or `hods`; unapproved user reads nothing; user cannot edit another user's comment; client cannot write `audit_logs`.
- Test the registration flow with Firebase test phone numbers before using real SMS.

## 9. Build and release
- APK for testing: in `eas.json` set profile `preview` to `{"android":{"buildType":"apk"}}`, then `eas build -p android --profile preview`.
- Google Play: `eas build -p android --profile production` (AAB), upload in Play Console, fill the data safety form, content rating and privacy policy, then internal testing, then production.
- iOS: `eas build -p ios --profile production`, upload with `eas submit`, test on TestFlight. Apple requires, for apps with user posts: a report button, a block option, content moderation and contact details. Give reviewers a demo account for each role.
- Keep the Android keystore safe (EAS can store it). Losing it blocks updates.
