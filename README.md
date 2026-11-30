Rewrite the entire `README.md` file in `D:\project-miya\nusantara_hybrid_pos_flutter` in clean, well-structured, judge-ready English for the Google **#BuildHybridAI 2026** hackathon submission. Also check `pubspec.yaml` and ensure `- assets/images/` is properly indented with 4 spaces under `assets:` so `flutter pub get` runs cleanly without YAML syntax errors.

Structure `README.md` with the following exact sections and technical facts:

1. **Title & Badges**:
   - Title: `# Nusantara Hybrid POS`
   - Subtitle: **Unified 5-Role, Blackout-Resilient & Router-Free F&B POS Ecosystem Powered by Firebase AI Logic (On-Device Gemini Nano + Cloud Gemini)**
   - Include clean text/markdown badges for: `Flutter & Dart`, `Firebase AI Logic (firebase_ai)`, `Firebase App Check`, `Cloud Firestore`, `Apache-2.0 License`, and `#BuildHybridAI 2026`.

2. **Direct Download & Submission Links**:
   - **Direct Android APK Download (v1.0.0):** `[Download app-release.apk (22.8 MB)](https://github.com/miyatyy/Nusantara-Hybrid-POS/releases/download/v1.0.0/app-release.apk)`
   - **GitHub Repository:** `https://github.com/miyatyy/Nusantara-Hybrid-POS`
   - **License:** Apache License 2.0 (`LICENSE`)

3. **Problem & Router-Free Hybrid Architecture**:
   - Explain the real-world SME problem: when power outages or unstable internet hit local cafés and restaurants, cloud-only POS apps freeze—and external Wi-Fi routers also shut down without electricity.
   - Highlight **100% Router-Free Blackout Resilience**: Nusantara Hybrid POS requires **zero external Wi-Fi router**. The Cashier Android device operates as a self-contained edge hub running an embedded **local HTTP server (`Port 8765`)** and **UDP discovery beacon (`Port 8766`)** over a **direct device-to-device phone hotspot**, while printing receipts and kitchen tickets directly to battery-powered thermal printers via **Bluetooth ESC/POS** (with TCP `Port 9100` support).
   - Once connectivity returns, offline transactions and inventory changes automatically reconcile to **Cloud Firestore** with idempotent deduplication.

4. **Hybrid AI Implementation (`firebase_ai` SDK)**:
   - Clearly document runtime usage of the official `firebase_ai` Flutter SDK:
     - **On-Device AI (Gemini Nano via Firebase AI Logic):** Parses natural-language cashier orders (e.g., *"2 Palm Sugar Latte less ice, 1 Croissant, cash 100k"*), extracts modifiers, calculates totals/change, and automatically deducts Bill-of-Materials (BOM) raw ingredient stock in under 1 second—working 100% offline during total blackouts.
     - **Cloud AI (Gemini via Firebase AI Logic):** Powers the **Analytics & AI** dashboard to analyze daily/weekly/monthly revenue, expenses, and net profit trends (`AI Business Insights`), and drafts personalized customer discount campaigns in the **AI WhatsApp Promo Broadcaster**.

5. **Security & Stage One Compliance**:
   - **Firebase App Check (`firebase_app_check`):** Activated at app startup (`main.dart`) using `AndroidDebugProvider` for Android testing and `ReCaptchaV3Provider` for Web to protect Cloud Firestore and AI endpoints.
   - **Zero Hardcoded Secrets or PII:** All optional third-party keys (e.g., `RECAPTCHA_V3_SITE_KEY`, Midtrans Sandbox, WhatsApp Gateway, or SMTP settings) are injected at build time via `--dart-define` or entered by the user at runtime inside in-app Settings.

6. **5 Unified Operational Roles (Single APK)**:
   - List all 5 roles accessible via the top-left **Navigation Sidebar (`☰`)**:
     1. **Role 1 — Cashier (POS Master):** AI Smart Order bar, quick prompt chips, BOM stock validation, cash/QRIS checkout, and instant Bluetooth receipt printing.
     2. **Role 2 — Queue Display:** Real-time order queue board calling ready orders.
     3. **Role 3 — Kitchen Kanban:** Live prep board with automatic kitchen ticket printing (`Pending` → `Cooking` → `Ready` → `Completed`).
     4. **Role 4 — Customer Order Tracker:** Live customer status tracker with queue ETA, *"Load Latest Order"* demo helper, and automatic session lock upon order completion.
     5. **Role 5 — Hardware & Auto-Print Hub:** Direct Bluetooth ESC/POS thermal printer pairing, local HTTP/UDP server diagnostics, and offline outbox sync monitor.

7. **Quick 3-Minute Judging Test Guide**:
   - **Step 1 — Install APK:** Download `app-release.apk` from the GitHub Releases link above and install on an Android device (Android 10+ recommended).
   - **Step 2 — Instant Demo Sign-In (No Email OTP Needed):** Tap **Quick Demo Access (No OTP Required)** on the login screen, or sign in with `judge@nusantarapos.demo` using static OTP `123456` (works completely offline without needing email delivery).
   - **Step 3 — Test On-Device AI Smart Order:** On Role 1 (Cashier), tap any quick prompt chip below the **AI Order** bar (e.g., `"2 Palm Sugar Latte less ice, 1 Croissant, cash 100k"`), tap **AI Order**, and complete **Pay / Checkout** to verify BOM stock deduction and queue number generation.
   - **Step 4 — Test Multi-Role Sync via Sidebar (`☰`):** Switch to **Role 3: Kitchen Kanban** to mark the order **Ready**, then inspect **Role 2: Queue Display** and **Role 4: Customer Tracker** (tap *Load Latest Order*).
   - **Step 5 — Test Zero-Internet & Router-Free Blackout Mode:** Enable **Airplane Mode** on the phone, place another AI order, and complete checkout—the transaction is processed locally by Gemini Nano and stored on-device without internet or an external router. Disable **Airplane Mode** to observe automatic sync to Cloud Firestore.
   - **Step 6 — Test Cloud AI Analytics:** Open the **Analytics** tab to view revenue/profit charts, AI Business Insights, and the AI WhatsApp Promo Broadcaster.

8. **Build & Run from Source**:
   - Include clean commands for `flutter pub get`, running with `--dart-define`, and building a clean release APK (`flutter build apk --release --target-platform android-arm64 --no-shrink`).
