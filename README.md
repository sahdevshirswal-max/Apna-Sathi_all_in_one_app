# APNA SAATHI 🇮🇳

**"आपका अपना, सबका साथी"** — *Proudly Made in India*

APNA SAATHI is a real, multi-service, bilingual (Hindi & English) Android platform built with Kotlin, Jetpack Compose, Material Design 3, Google Sign-In (Credential Manager), Cloud Firestore, Firebase App Check, Firebase AI Logic (Gemini), Play Services GPS Location, and a TypeScript/Express + Firebase Cloud Functions payment & security backend.

---

## Core Capabilities

1. **Indian Tricolor First-Launch Experience**:
   - Animated Saffron, White, and India Green flag with a mathematically proportioned 24-spoke Navy-Blue Ashoka Chakra, replayable anytime from Settings.
2. **10 Integrated Services**:
   - Food Delivery, Grocery Delivery, Medicine Ordering (with prescription compliance acknowledgment), Hotel & Room Booking, Taxi & Vehicle Booking, Driver Services, Home Services, Local Shops Directory, Parcel Delivery, and Customer Support.
3. **Role-Isolated Accounts & Private Owner Command**:
   - Customer, Shopkeeper, Restaurant Owner, Hotel Owner, Driver, Delivery Partner, Service Provider, plus a strictly private Owner/Super Admin Console (`vishalkingvishal653@gmail.com`) hidden from normal users and enforced on both `firestore.rules` and the backend API.
   - Multi-factor Owner gate using Trusted Device registration + salted SHA-256 PIN + Android `BiometricPrompt`.
4. **Private Owner AI Manager (Firebase AI Logic)**:
   - Hindi & English text and voice (`SpeechRecognizer` + `TextToSpeech`) diagnostics powered by `gemini-4-hydrogen` with automatic `gemini-3.5-flash-lite` failover.
   - Enforces a strict `PrivacyRedactor` firewall: bank accounts, IFSC, cards, OTPs, passwords, Aadhaar, and PAN are never sent to AI.
5. **Real Payments & GPS Tracking**:
   - Razorpay/UPI payment initiation + server-side HMAC-SHA256 verification (`backend/src/razorpay.ts`), refund requests, withdrawal approvals, and live partner GPS tracking.

---

## Firebase & OAuth Setup

- **Firebase Project ID**: `gen-lang-client-0243661609`
- **Firestore Enterprise Database ID**: `ai-studio-android-apnasaat-096ade9d-7eb6-4b47-9f3d-2615d0a16c90` (defined in `app/src/main/res/values/firebase_applet_config.xml`)
- **Google Sign-In**: Configured via `app/google-services.json` and `R.string.default_web_client_id`.
- **Phone OTP (Optional Linking)**: Enable **Phone** sign-in provider in Firebase Console -> Authentication -> Sign-in method to use real SMS OTP linking in Settings.
- **Firebase AI Logic & App Check**: Configured via `configureAppCheck(this, intent)` in `MainActivity.onCreate()`. For release builds, `recaptcha_site_key` is already included in `firebase_applet_config.xml`.

---

## Backend Deployment (`backend/`)

1. Navigate to `backend/` and install dependencies:
   ```bash
   cd backend
   npm install
   npm run build
   npm test
   ```
2. Copy `backend/.env.example` to `backend/.env` (or configure Secret Manager in Cloud Functions / Cloud Run) and set:
   - `RAZORPAY_KEY_ID`
   - `RAZORPAY_KEY_SECRET`
   - `ALLOWED_ORIGINS`
3. Deploy to Firebase Cloud Functions (`firebase deploy --only functions`) or run on Node 20+ (`npm start`).
4. Set `APNA_SAATHI_BACKEND_URL` and `RAZORPAY_KEY_ID` in AI Studio **Secrets** (never commit `.env` or private secrets).

---

## आसान हिंदी इंस्टॉलेशन गाइड (Easy Hindi Guide)

1. **Android Studio में खोलें**: `ApnaSathi-Complete-Source.zip` को अनज़िप करें और Android Studio में प्रोजेक्ट खोलें।
2. **APK बनाएं**: ऊपर दिए गए मेनू से `Build > Build Bundle(s) / APK(s) > Build APK(s)` चुनें, या टर्मिनल में `./gradlew :app:assembleDebug` चलाएं।
3. **फ़ोन पर इंस्टॉल करें**: बनी हुई `app-debug.apk` फ़ाइल को अपने Android फ़ोन में ट्रांसफर करें, "Install unknown apps" अनुमति दें और इंस्टॉल करें।
4. **अपडेट करने के लिए**: नया कोड या APK बनाने के बाद बस नया APK इंस्टॉल करें — आपका सारा डेटा Cloud Firestore में सुरक्षित रहेगा।
5. **प्रोडक्शन सेटअप**: वास्तविक Razorpay पेमेंट के लिए `backend/` को Firebase Cloud Functions पर डिप्लॉय करें और Secrets पैनल में `APNA_SAATHI_BACKEND_URL` व `RAZORPAY_KEY_ID` जोड़ें।
