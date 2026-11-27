# Privacy Policy for AudioPace

**Effective & Last Updated:** November 27, 2026  
**Extension:** AudioPace – Video Speed, Silence Skip & Clear Speech  
**Publisher:** Fagerhierta Consulting AB (Sweden)

Fagerhierta Consulting AB ("we", "us", or "our") built **AudioPace** with a strict **privacy-by-design, local-first** architecture. This Privacy Policy explains what information AudioPace processes, what stays strictly on your device, and how optional Pro licensing and payments are handled.

---

## 1. Summary at a Glance

- **Zero Audio, Video, or Browsing Telemetry:** AudioPace does **not** collect, record, transmit, or sell your watch history, browsing history, search queries, visited URLs, video titles, audio streams, or video frames.
- **100% Local Media Processing:** All voice activity detection, syllable cadence tracking, silence skipping, and vocal clarity enhancement run **100% locally inside your browser**.
- **No Analytics or Ad Trackers:** AudioPace contains no third-party analytics SDKs, advertising networks, tracking pixels, or telemetry scripts.
- **Optional External Payment Processing Only:** External network requests occur **only** to `extensionpay.com` (and Stripe Checkout when upgrading) to verify or restore an optional **AudioPace Pro** license.

---

## 2. Local Audio & Video Processing

All real-time audio analysis—including voice activity detection (VAD), ambient noise-floor calibration, dynamic syllable pacing, silence acceleration, and vocal clarity EQ/compression—executes entirely within your browser's local memory using standard browser media APIs (`Web Audio API` and `HTMLMediaElement`).

- Audio and video streams are analyzed in volatile memory in real time and are **never** recorded, stored, or uploaded to any server.
- When you use the optional **"Activate on this tab"** button on non-YouTube HTML5 video websites, AudioPace attaches strictly to the local `<video>` element on that active tab without reading, scraping, or transmitting surrounding webpage content or personal data.

---

## 3. Data Stored Locally on Your Device

AudioPace uses Chrome's local extension storage (`chrome.storage.local`) exclusively on your own device (not synced to external cloud servers) to store:

1. **Playback & Audio Preferences:** Your chosen speech speed, silence speed, Dynamic Pacing profile, sensitivity threshold, hangover/ramp timings, vocal clarity toggle, Bypass state, and HUD/ETA visibility settings.
2. **Saved Channel & Website Profiles:** Custom playback settings linked locally to a YouTube creator identifier (e.g., `@ChannelHandle` or channel ID) or website hostname (when activated on an HTML5 video page) so your preferred settings load automatically on return visits. **These profiles never leave your device.**
3. **Offline Time-Saved Counter & UI State:** An offline counter of cumulative playback time saved, the local start timestamp of your 7-day Pro trial, and one-time UI dismissal flags (such as hiding a dismissed notice).
4. **Local License Cache:** When using Pro or restoring a purchase, a cached copy of your license status (`paid`, plan type, and timestamps) and an anonymous ExtensionPay installation key so Pro features continue working reliably offline.

### Your Controls Over Local Data (View, Export & Delete)
- **Inspect & Delete Individual Profiles:** Open the AudioPace popup and click **Manage** under *Active Profile* to inspect storage usage or delete any saved channel or website profile individually.
- **Manual Local Backup:** You may optionally export or import your profiles as a `.json` file saved directly to your own computer.
- **Complete Removal:** Uninstalling AudioPace from Chrome (or clearing extension site/storage data in browser settings) permanently deletes all locally stored settings, profiles, counters, and cached license data from your device.

---

## 4. Browser Permissions Disclosure

AudioPace requests the minimum permissions required to function:

| Permission | Purpose |
|---|---|
| `storage` | Saves your speed settings, per-channel/site profiles, time-saved counter, and cached license status locally on your device. |
| `activeTab` & `scripting` | Allows you to optionally activate AudioPace on non-YouTube HTML5 video pages **only** when you explicitly click *"Activate on this tab"*—avoiding broad *"read and change all your data on all websites"* permissions. |
| `https://*.youtube.com/*` & `https://*.youtube-nocookie.com/*` | Automatically attaches local voice detection, silence skipping, vocal clarity processing, and the in-player HUD badge on YouTube video players. |
| `https://extensionpay.com/*` | Communicates with ExtensionPay solely to manage optional Pro license activation, purchase status verification, and account sign-in/restoration. |

---

## 5. Optional Pro Licensing & Third-Party Payment Services

AudioPace includes a local 7-day Pro trial that requires no account, email address, or payment card. External communication occurs **only** if you choose to upgrade to **AudioPace Pro** or click **Restore purchase / Sign in**:

1. **ExtensionPay ([extensionpay.com](https://extensionpay.com)):**
   - Used for license management and cross-device purchase restoration.
   - Generates a random, anonymous installation API key (`extensionpay_api_key`) when you open the upgrade or login page, and associates your paid license with the email address you enter at checkout so you can sign in and restore Pro access on other devices or after reinstalling Chrome.
2. **Stripe ([stripe.com/privacy](https://stripe.com/privacy)):**
   - Processes all subscription and one-time license payments directly on Stripe-hosted, PCI-DSS Level 1 compliant checkout pages (supporting payment cards, Apple Pay, and Stripe Link).
   - **Neither AudioPace nor Fagerhierta Consulting AB ever sees, collects, or stores your credit card numbers or banking credentials.**

---

## 6. Data Sharing & Chrome Web Store Limited Use Compliance

- We do **not** sell, rent, trade, or transfer any user data to third parties, data brokers, or advertising platforms.
- We do **not** use or transfer user data for personalized advertising, retargeting, creditworthiness assessment, or lending purposes.
- AudioPace's use and transfer of information received from Google/Chrome APIs adheres strictly to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq/), including the **Limited Use** requirements.

---

## 7. Data Retention & Your Privacy Rights (GDPR / EEA)

- **On-Device Data:** Retained solely in your browser on your local device until you delete it or uninstall the extension.
- **Billing & License Records (Pro Customers Only):** If you purchase AudioPace Pro, your license email and Stripe transaction metadata are retained for as long as necessary to provide ongoing license restoration (including Lifetime licenses) and to comply with Swedish and EU statutory bookkeeping and tax regulations.
- **Your Rights:** Under the EU General Data Protection Regulation (GDPR) and applicable privacy laws, Pro customers may request access to, rectification of, or erasure of their license account email record (subject to statutory accounting retention rules) by contacting us below.

---

## 8. Changes to This Privacy Policy

If we update this Privacy Policy to reflect new features or legal requirements, we will publish the revised policy in this repository and update the **Effective & Last Updated** date at the top of this page.

---

## 9. Contact

If you have any questions, requests, or concerns regarding this Privacy Policy or AudioPace's privacy practices, please contact:

**Fagerhierta Consulting AB**  
Email: `nicklas.fagerhierta@fagerhiertaconsulting.com`  
Repository: [https://github.com/fagerhiertaconsulting/audiopace-privacy](https://github.com/fagerhiertaconsulting/audiopace-privacy)
