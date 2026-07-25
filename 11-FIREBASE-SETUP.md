> **LEGACY — describes Orbit Ride (pre-pivot).** This codebase is now **Fetcha** (see CLAUDE.md, 00-PRD, 02-DATA-MODEL, 09-ROADMAP). Structural patterns still apply; domain specifics do not.

# 11 — Firebase Setup (real phone OTP)

Everything in the code is already wired for Firebase phone-OTP auth. These are
the **manual Console steps only you can do** (they need your Google account),
plus exactly where each downloaded file goes. Until these are done, the apps run
on the **dev bypass** (`AUTH_DEV_BYPASS` / `ORBIT_DEV_AUTH`) — see
`docs/03` and the auth code in `backend/apps/accounts/`.

> Secrets: `google-services.json`, `GoogleService-Info.plist`,
> `serviceAccountKey.json` are all already in `.gitignore` — never commit them.

## App identifiers (already set)
- Customer Android/iOS id: `com.orbitride.orbit_customer`
- Rider Android/iOS id: `com.orbitride.orbit_rider`

## 1. Create the Firebase project
1. https://console.firebase.google.com → **Add project** → name it e.g. `orbit-ride` → create.
2. **Build → Authentication → Get started → Sign-in method → Phone → Enable → Save.**
3. (Optional, for testing without real SMS) Authentication → Sign-in method → Phone →
   **Phone numbers for testing** → add e.g. `+2348000000000` / code `123456`.

## 2. Register the Android apps (do this twice — customer & rider)
1. Project settings (⚙) → **Your apps → Add app → Android.**
2. Package name = the app id above (`com.orbitride.orbit_customer`, then `..._rider`).
3. **Add the SHA-1 + SHA-256** (required for phone auth):
   ```bash
   cd apps/customer/android && ./gradlew signingReport   # copy debug SHA-1 & SHA-256
   ```
   (repeat in `apps/rider/android`). Add release SHAs later for production.
4. Download **`google-services.json`** and place it at:
   - `apps/customer/android/app/google-services.json`
   - `apps/rider/android/app/google-services.json`
   The Gradle `com.google.gms.google-services` plugin is already applied — it picks these up.

## 3. Register the iOS apps (twice)
1. Add app → **iOS** → bundle id = the same app ids.
2. Download **`GoogleService-Info.plist`** and add it to each app's
   `ios/Runner/` **via Xcode** (drag into the Runner target so it's bundled).
3. Phone auth on iOS uses a reCAPTCHA fallback — add the **REVERSED_CLIENT_ID**
   (from the plist) as a URL scheme in `ios/Runner/Info.plist`:
   ```xml
   <key>CFBundleURLTypes</key>
   <array><dict><key>CFBundleURLSchemes</key>
     <array><string>REVERSED_CLIENT_ID_FROM_PLIST</string></array>
   </dict></array>
   ```

## 4. Backend service account (token verification)
1. Project settings → **Service accounts → Generate new private key** → download JSON.
2. Save it as `backend/serviceAccountKey.json` (gitignored).
3. In `backend/.env`:
   ```
   FIREBASE_CREDENTIALS=./serviceAccountKey.json
   AUTH_DEV_BYPASS=False
   ```
4. Validate:
   ```bash
   cd backend && .venv/bin/python manage.py firebase_check
   ```
   Expect: "Firebase Admin initialized OK (project: …)" and dev bypass OFF.

## 5. Turn the apps to real auth
Run the apps with the dev bypass off (so they use Firebase, not `dev:` tokens):
```bash
flutter run --dart-define=ORBIT_DEV_AUTH=false \
  --dart-define=ORBIT_API_BASE=http://10.0.2.2:8000   # Android emulator → host
```
On a real device set `ORBIT_API_BASE` to your machine's LAN IP / tunnel.

## 6. End-to-end smoke
1. Backend running; `firebase_check` green.
2. Customer app → enter your phone → receive SMS (or use a test number) → verify →
   you land on Home (a `users` row is created).
3. Rider app → same → onboarding → KYC → "pending"; approve from the admin console.

## Notes
- `Firebase.initializeApp()` (in each app's `main.dart`) auto-reads the bundled
  config on Android/iOS — no `firebase_options.dart` needed for those platforms.
  If you later target web/desktop, run `flutterfire configure` and pass options.
- If an Android build fails with `File google-services.json is missing`, you
  haven't placed the file from step 2 yet.
- `firebase_auth` needs `minSdk >= 23`; the Flutter default already satisfies this.