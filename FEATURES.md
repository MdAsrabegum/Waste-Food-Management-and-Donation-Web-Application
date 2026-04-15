# WasteLess — Features & Implementation

This document describes what each major feature does in the Waste Food Management and Donation web app, where it lives in the codebase, and how it works technically. The app is **100% client-side**: HTML, CSS, JavaScript, **localStorage** for data, and **sessionStorage** for the logged-in session.

---

## Architecture overview

| Layer | Role |
|--------|------|
| **Pages** (`.html`) | Structure, forms, and which scripts load |
| **`js/storage.js`** | Single JSON blob in `localStorage` under key `wfm_app_v1`: users, donations, requests, chat history |
| **`js/session.js`** | Current user id + role in `sessionStorage` |
| **`js/layout.js`** | Injects the top navigation and mounts the floating chatbot |
| **Feature scripts** | `app-*.js`, `login.js`, `register.js` — page-specific behaviour |

```text
User → Page → WFMSession (who am I?) → WFMStorage (read/write data) → DOM update
```

---

## 1. User registration & login (donors & consumers)

**What it does**

- New users pick a **role**: **donor** (list food) or **consumer** (browse and request).
- Login checks email + password and opens the right area: donor → dashboard, consumer → browse.

**How it’s implemented**

- **`register.html`** + **`js/register.js`**: collects name, email, phone, city, optional geolocation, password. Password is hashed with **SHA-256** via **`js/crypto-hash.js`** (Web Crypto API). User rows are appended with **`WFMStorage.addUser()`** in **`js/storage.js`**.
- **`login.html`** + **`js/login.js`**: finds user by email, hashes the entered password, compares to stored hash, then **`WFMSession.login(userId)`** in **`js/session.js`**.
- Logged-in users hitting login/register are redirected to the correct home page (same scripts).

**Data**

- Users stored in `state.users` with fields such as `id`, `email`, `passwordHash`, `role`, `name`, `phone`, `city`, optional `lat` / `lng`.

---

## 2. Food donation form (leftover details + image)

**What it does**

- Donors create a listing: title, description, category, quantity/unit, event/context, **expiry**, pickup address, optional **photo**, optional **pickup coordinates**.

**How it’s implemented**

- **`donate.html`** + **`js/app-donate.js`** (guarded for **donor** only via **`WFMSession.requireRole(['donor'])`**).
- On submit, **`WFMStorage.addDonation()`** writes one object into `state.donations`.
- Image file is read as a **data URL** (base64) for storage inside JSON (demo approach; not ideal for huge files).
- **Minimum expiry** is enforced in the UI (`datetime-local` `min` set to “now”) and again on submit (must be in the future).

**Data**

- Donations include `donorId`, `title`, `quantity`, `unit`, `category`, `expiryAt`, `pickupAddress`, `pickupLat` / `pickupLng`, `imageDataUrl`, simulated `freshnessScore` / `freshnessLabel`, `wasteRiskScore` / `wasteRiskText`, and `status` (starts as `available`).

---

## 3. Food listing (browse)

**What it does**

- Consumers see **available** donations that are **not expired**, with filters and sorting.

**How it’s implemented**

- **`browse.html`** + **`js/app-browse.js`** (role: **consumer**).
- Loads **`WFMStorage.listDonations()`**, keeps `status === 'available'` and `expiryAt > now`.
- **Category** filter and **sort**: soonest expiry vs **distance** (when coordinates allow).

**Data**

- Read-only over `donations`; no server.

---

## 4. Request system (consumer → donor)

**What it does**

- Consumer clicks **Request** on a listing; donor sees **pending** requests on the dashboard and can **approve** or **reject**.

**How it’s implemented**

- **`js/app-browse.js`**: **`WFMStorage.addRequest({ donationId, consumerId, message })`**. Blocks duplicate pending requests, expired items, or non-available donations (**`js/storage.js`**).
- **`donor-dashboard.html`** + **`js/app-donor-dashboard.js`**: lists pending requests for this donor’s donations.
- **`WFMStorage.approveRequest(requestId, donorId)`**: marks one request **approved**, **rejects** other pendings for the same donation, sets donation **`status`** to **`reserved`**.
- **`WFMStorage.rejectRequest(...)`**: marks that request rejected only.

**Data**

- `state.requests`: `donationId`, `consumerId`, `status` (`pending` | `approved` | `rejected`), timestamps, optional `message`.

---

## 5. Location-based matching (distance & city)

**What it does**

- Prefer **distance** when both the consumer and the donation have latitude/longitude; otherwise fall back to **same city** as an approximate match.

**How it’s implemented**

- **`js/geo.js`**: **Haversine** formula `distanceKm(lat1, lng1, lat2, lng2)`; `normalizeCity()` for case-insensitive city compare; **`recommendNgos()`** (see NGOs below).
- **Registration** / **browse**: **“Use my location”** uses **`navigator.geolocation`**; coords saved on the user via **`WFMStorage.updateUserCoords()`** (browse reloads after success).
- **`js/app-browse.js`**: for each donation, distance uses **consumer** `lat/lng` and donation **`pickupLat` / `pickupLng`**. If distance is unknown but donor and consumer **cities** match, UI shows an **approximate (same city)** style hint.

---

## 6. AI-based food freshness (image upload) — **simulation**

**What it does**

- After the user selects an image, the app shows a **numeric score** and a **label** that *look* like AI analysis.

**How it’s implemented**

- **`js/ai-sim.js`**: reads image bytes and a downscaled canvas sample, mixes brightness and a small hash-based tweak, maps to **0–100** and labels such as “Likely fresh (demo)”. Clearly **not** real food safety testing.
- **`js/app-donate.js`**: runs **`WFMAiSim.analyzeImageFile(file)`** before save; stores score/label on the donation.

**Limitation**

- For demonstration only; do not use for real spoilage or safety decisions.

---

## 7. Smart NGO recommendation (nearest NGO)

**What it does**

- Suggests a short list of **NGOs** “near” the user or aligned by **city**.

**How it’s implemented**

- **`js/seed-ngos.js`**: static array `WFM_NGO_SEED` (name, city, lat, lng, focus).
- **`js/geo.js`** → **`WFMGeo.recommendNgos(userLat, userLng, userCity, limit)`**: sorts by distance when coords exist; otherwise prioritizes **same city**, then others (with “outside your city” style messaging where relevant).
- **`js/app-browse.js`**: renders the sidebar list next to listings.

---

## 8. Food waste prediction (quantity & events)

**What it does**

- Shows a **waste risk score** and short explanation from quantity, unit, **event** type, and **food category**.

**How it’s implemented**

- **`js/waste-predict.js`**: heuristic function **`WFMWastePredict.predict(quantity, unit, eventTag, category)`** with fixed coefficients in `COEFF`.
- **`js/app-donate.js`**: updates the preview text as fields change and saves scores on the donation.

---

## 9. Chatbot (guidance & support)

**What it does**

- Floating **Help** button opens a panel with **quick prompts** and a simple text box.

**How it’s implemented**

- **`js/chatbot.js`**: keyword / regex matching on user text → canned answers (`WFMChatbot.reply`).
- **`js/layout.js`** → **`WFMLayout.mountChatbot()`**: builds the UI, appends user/bot lines, and logs to **`WFMStorage.appendChatMessage()`** (optional history in `state.chatHistory`).

---

## 10. Expiry time alerts (food safety awareness)

**What it does**

- Visual **badges** for time until expiry: e.g. comfortable window vs **expiring soon** vs **expired**.

**How it’s implemented**

- **`js/ui.js`**: **`WFMUi.expiryInfo(iso)`** returns label + CSS class (`badge--ok` / `badge--warn` / `badge--bad`).
- Used on **browse** cards, **donor dashboard** listing, and request flows as needed.
- **`WFMStorage.addRequest`** refuses new requests if the donation is already past **`expiryAt`**.

---

## 11. Contact sharing after request approval

**What it does**

- **Consumer** sees donor **phone**, **email**, and **pickup address** (if saved) only when the request is **approved**.
- **Donor** sees consumer contact in an **alert** when they approve (quick coordination).

**How it’s implemented**

- **`js/app-my-requests.js`**: if `request.status === 'approved'`, loads donor user and donation and renders contact block.
- **`js/app-donor-dashboard.js`**: on approve, reads consumer from **`WFMStorage.getUserById`** and shows details in **`alert()`**.

---

## 12. Responsive design (mobile & desktop)

**What it does**

- Layout adapts to narrow screens: collapsible nav, stacked grids, touch-friendly buttons.

**How it’s implemented**

- **`css/variables.css`**: theme tokens (colors, spacing, radius).
- **`css/base.css`**: typography, page shell, focus styles (`:focus-visible`).
- **`css/components.css`**: header, cards, forms, chatbot, breakpoints (e.g. `@media (max-width: 768px)` for the nav toggle).

---

## Security & demo notes

- Data lives in the **browser**; anyone with the machine can open DevTools and read or edit **localStorage**. This is acceptable for coursework / demos, **not** for production.
- Passwords are **hashed** but there is no salt per user in this demo; a real system would use a server and proper credential storage.
- **Freshness AI** and **waste risk** are **educational simulations**, not certified assessments.

---

## File map (quick reference)

| Topic | Main files |
|--------|------------|
| Persistence | `js/storage.js` |
| Session | `js/session.js` |
| Password hashing | `js/crypto-hash.js` |
| Register / login | `register.html`, `login.html`, `js/register.js`, `js/login.js` |
| Donation flow | `donate.html`, `js/app-donate.js` |
| Donor inbox | `donor-dashboard.html`, `js/app-donor-dashboard.js` |
| Consumer browse | `browse.html`, `js/app-browse.js` |
| Consumer requests | `my-requests.html`, `js/app-my-requests.js` |
| Nav + chatbot shell | `js/layout.js` |
| Chatbot logic | `js/chatbot.js` |
| Geo + NGOs | `js/geo.js`, `js/seed-ngos.js` |
| Freshness sim | `js/ai-sim.js` |
| Waste heuristic | `js/waste-predict.js` |
| Expiry badges | `js/ui.js` |
| Styles | `css/variables.css`, `css/base.css`, `css/components.css` |

---

*Generated to describe the current WasteLess implementation. Update this file if you change behaviour or file names.*
