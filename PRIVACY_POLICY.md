# Privacy Policy for TabLoque

**Last Updated:** December 10, 2026

TabLoque ("we", "our", or "the Extension") is committed to protecting your privacy. This Privacy Policy explains how TabLoque handles your data when you use the TabLoque Chrome Extension.

---

### 1. Single Purpose
TabLoque is a visual, drag-and-drop bookmark manager and productivity workspace that replaces your default Chrome New Tab page with liquid-glass bookmark boards, heading-only notes, live watch and calendar widgets, and customizable themes.

---

### 2. Information We Handle & Where It Is Stored

- **Account Information (Firebase Authentication):** When you create an account or sign in, we collect your **email address** and authentication credentials via Google Firebase Authentication to identify your account, manage your 1-day free trial, and support password resets.
- **Workspace Data (Local & Cloud Firestore):** Your bookmarks, boards, pages, notes, widgets, and appearance preferences (themes, typography, borders, privacy mode) are stored locally in `chrome.storage.local` and synchronized to your private user document (`users/{uid}`) in Google Cloud Firestore.
- **Custom Wallpapers (Local Only):** Any custom background image you upload is stored **exclusively on your device** in `chrome.storage.local` and is never uploaded to our cloud database.
- **Subscription & License Status:** If you upgrade to TabLoque Pro via Gumroad, your Pro activation status, license key, and purchase email are stored in `users/{uid}/billing/pro` in Firestore so your Pro access stays synced across your devices.

> **We do not operate tracking servers, third-party analytics, or ad networks.** We never sell, rent, or monetize your personal data or browsing bookmarks.

---

### 3. Permissions Justification

TabLoque requests only the minimum permissions necessary to function:

| Permission | Purpose |
| :--- | :--- |
| `storage` & `unlimitedStorage` | To store and persist your boards, bookmarks, notes, widgets, and appearance preferences locally in your browser. |
| `tabs` & `activeTab` | Used solely when you press the quick-save shortcut (`Ctrl+Shift+Y` or `Cmd+Shift+Y`) to read the URL and title of the active tab so it can be added to your bookmarks board. |
| `favicon` | Used to display website icons (favicons) next to your saved bookmarks directly from Chrome's local cache. |
| `https://api.gumroad.com/*` | Used solely to verify your Gumroad license key when you activate TabLoque Pro. |

---

### 4. Third-Party Services

- **Google Firebase (Authentication & Cloud Firestore):** Used to authenticate your account and synchronize your workspace data across devices. Firestore security rules restrict access so only your authenticated account (`request.auth.uid == userId`) can read or write your data.
- **Gumroad:** Used for optional TabLoque Pro purchases and license key verification. All payment details are processed directly by Gumroad; TabLoque never sees or stores your credit card or payment information.

---

### 5. Data Retention and Deletion

- All workspace data can be exported as a JSON backup at any time via **Settings → Backup & Import**.
- You can clear local data via **Settings → Reset to Default**, or by uninstalling the extension from `chrome://extensions`.
- To request permanent deletion of your Firebase Authentication account and Firestore cloud data, please contact the developer below.

---

### 6. Contact & Support

If you have questions regarding this Privacy Policy or data deletion requests, please contact:
- **Developer:** Hannan Siddiqui
- **Repository:** [GitHub - TabLoque](https://github.com/hannan-siddiqui/TabLoque)
