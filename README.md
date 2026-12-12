# NS IT Student Platform

A student-only marketing & rewards platform for **NS IT Academy** (Sreenagar,
Munshiganj). Each student in a batch gets:

- a personal share link (`go.html?s=<studentId>`) that redirects visitors to
  that student's own Adsterra direct link, and
- a course sell link to promote admissions.

Unique daily visits through the share link earn the student **coins**. Coins
can be redeemed for a discount (redeem tiers set by the admin), and credited
course admissions earn a bonus. The admin manages batches, students, links,
coins, admissions and redeem requests from the admin panel.

It is a plain static site (HTML + Firebase compat SDK v10 from CDN) — no build
step, no server. Firebase Authentication + Cloud Firestore are the backend,
and `firestore.rules` is the security boundary.

---

## Architecture

```
Visitor clicks student's share link
        │
        ▼
  go.html?s=<studentId>            (public, no sign-in)
        │  1. reads students/{uid}  → directLink, active
        │  2. Firestore transaction:
        │       visits/{studentId}_{visitorId}_{YYYY-MM-DD}  (create once)
        │       + students/{uid} counters & coins update
        ▼
  location.replace(student.directLink)     (Adsterra direct link)

Student signs in ──► index.html ──► own stats, share/sell links,
                                    leaderboard, redeem requests
Admin signs in   ──► admin.html ──► batches, students, links, coins,
                                    admissions, redeems, settings
        │
        ▼
  Firebase Auth (email/password) + Cloud Firestore (firestore.rules)
```

- **Visitor identity:** `go.html` stores a random UUID in the visitor's
  browser `localStorage` under `nsit_visitor_id`. A visit counts **once per
  visitor per student per calendar day** (visitor's local date).
- **Coins from visits** are computed from cumulative visits, so fractional
  progress is never lost:

  ```
  delta = floor(newTotalVisits × coinPer100Clicks / 100)
        − floor(oldTotalVisits × coinPer100Clicks / 100)
  ```

  At the default rate of **10 coins per 100 clicks**, a student earns
  1 coin per 10 unique visits (the 10th, 20th, 30th… visit adds 1 coin).
- **Redirect safety:** if the student is missing, inactive, or has no valid
  `http(s)` direct link, `go.html` shows a clean "link not available" NS IT
  Academy page and does not redirect. If counting fails or takes more than
  ~3 seconds but the direct link is already known, the visitor is redirected
  anyway — counting never blocks the visitor.

## Files

| File | Purpose |
|---|---|
| `index.html` | Student app — sign-in, dashboard, share/sell links, leaderboard, redeem |
| `admin.html` | Admin panel — batches, students, links, coins, admissions, redeems, settings |
| `go.html` | Public redirect + unique-visit counter (the link students share) |
| `config.js` | `window.FIREBASE_CONFIG = { … }` — paste your Firebase web config here |
| `firestore.rules` | Firestore security rules (publish in Firebase Console) |
| `README.md` | This file |

All HTML files load the Firebase **compat SDK v10** from the Google CDN and
then `config.js`, so they must stay in the same folder.

## Data model

### `students/{uid}` — doc id is the student's Firebase Auth UID

| Field | Type | Meaning |
|---|---|---|
| `name` | string | Student's full name |
| `email` | string | Login email |
| `batchId` / `batchName` | string | Batch the student belongs to |
| `roll` | string | Roll number (as entered by admin) |
| `directLink` | string | Student's own Adsterra direct link (redirect target) |
| `courseSellLink` | string | Course landing / enrolment link the student promotes |
| `coins` | number | Current coin balance |
| `totalCoinsEarned` | number | Lifetime coins earned (never decreases) |
| `totalVisits` | number | Lifetime unique daily visits counted |
| `todayVisits` / `todayCoins` | number | Visits / coins for `todayDate` (reset on a new day) |
| `todayDate` | string | `YYYY-MM-DD` the today counters belong to |
| `weekVisits` | map | `YYYY-MM-DD → count`, pruned to the last 7 days |
| `admissions` | number | Credited course admissions |
| `active` | boolean | Inactive students' links stop redirecting/counting |
| `createdAt` | timestamp | Account creation time |

### `students/{uid}/coin_history/{id}`

`title`, `detail`, `amount`, `createdAt` — admin-written entries (manual coin
adjustments, admission bonuses, redeem approvals). Visit-earned coins
intentionally have **no** history entry; they are visible in the counters.

### `batches/{id}`

`name`, `createdAt`, `active`.

### `settings/config` (single document)

| Field | Meaning |
|---|---|
| `coinPer100Clicks` | Coins earned per 100 unique visits (default `10`) |
| `admissionBonusCoins` | Coins credited per admission |
| `redeemTiers` | Array of `{ coin, off }` — e.g. `{coin: 500, off: 500}` = 500 coins → ৳500 discount |
| `adminEmails` | Emails allowed to open the admin panel UI (see note in setup) |

### `admins/{uid}`

`email`. Existence of this doc is what makes an account an admin in the
security rules.

### `visits/{studentId}_{visitorId}_{YYYY-MM-DD}`

`studentId`, `visitorId`, `date`, `createdAt`. One doc per counted visit —
its existence is the once-per-day dedupe lock.

### `redeem_requests/{id}`

`studentId`, `name`, `batchName`, `coins`, `off`, `status`
(`pending` → approved/rejected by admin), `createdAt`.

## Security rules summary (`firestore.rules`)

- **Admin** = signed in **and** an `admins/{uid}` doc exists.
- `settings/config`: public read (go.html needs the coin rate before any
  sign-in), admin write.
- `students`: single-doc `get` is public — `go.html` must resolve the
  redirect for unauthenticated visitors, and the uid is already in the shared
  link. `list` (leaderboard) requires sign-in, so the collection cannot be
  enumerated publicly. Create/delete are admin-only. Update is admin-only,
  **except** the scoped visit increment: a public update may touch only
  `totalVisits, todayVisits, todayCoins, todayDate, weekVisits, coins,
  totalCoinsEarned`, must add exactly 1 visit, keep `todayVisits ≤
  totalVisits`, never decrease coins, and add at most 1000 coins in one visit
  (sanity cap), with daily counters resetting/incrementing consistently.
  A student therefore **cannot edit their own doc** (coins, links, batch…).
- `visits`: public create only, with the exact
  `{studentId}_{visitorId}_{date}` id, a UUID visitor id, a real student, and
  a server timestamp. `create` only fires when the doc does not exist — that
  is the dedupe. Single-doc `get` is public because the `go.html` transaction
  must check existence before counting; the id contains a random visitor
  UUID, so it only reveals "this browser already visited today". List is
  admin-only; update/delete are denied to all clients.
- `redeem_requests`: a signed-in student creates only their own request with
  `status: 'pending'`; owner/admin read; admin updates/deletes.
- `coin_history`: owner/admin read; admin write.
- `batches`: signed-in read, admin write.
- `admins`: read own doc or as admin; admin write. The **first** admin doc
  must be created manually in the Firebase Console.
- Everything else is denied by default.

> Note: because `students/{uid}` single-doc reads are public, anyone holding a
> student's share link can read that one student's doc (including email).
> Do not store sensitive data (phone, NID, address, payment numbers) in the
> student doc.

---

## Deploy — step by step

### 1. Create the Firebase project

1. Go to <https://console.firebase.google.com> → **Add project** → name it
   (e.g. `nsit-student-platform`) → create. Google Analytics is optional.
2. In the project, click the **Web** icon (`</>`) to register a web app
   (nickname e.g. `nsit-student`). Firebase shows a `firebaseConfig` object —
   keep it for step 4.

### 2. Enable Authentication

1. Left menu → **Build → Authentication → Get started**.
2. **Sign-in method** tab → enable **Email/Password** → Save.

### 3. Create Firestore

1. Left menu → **Build → Firestore Database → Create database**.
2. Choose **Production mode** (the rules in step 5 replace the defaults) and a
   region close to Bangladesh (e.g. `asia-south1` Mumbai or
   `asia-southeast1` Singapore) → Enable.

### 4. Paste the config into `config.js`

Open `config.js` and replace the `YOUR_…` placeholders with the values from
your web app's `firebaseConfig` (Project settings → General → Your apps):

```js
window.FIREBASE_CONFIG = {
  apiKey: "AIza…",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef…"
};
```

The web `apiKey` is not a secret by itself — access is controlled by
Authentication + the security rules. Never put a service-account key in this
repo.

### 5. Publish the security rules

Firestore Database → **Rules** tab → delete the default text → paste the
entire contents of `firestore.rules` → **Publish**.
(Or with the Firebase CLI: `firebase deploy --only firestore:rules`.)

Do this **before** sharing any links — until then the database is either
locked (production defaults) or open (test mode), neither of which you want.

### 6. Create the first admin + settings

The rules only let existing admins write `admins/` and `settings/`, so the
first ones are created by hand in the console (the console bypasses rules):

1. **Authentication → Users → Add user** — create the admin login
   (email + password). Copy the new user's **UID**.
2. **Firestore → Data → Start collection** → collection id `admins` →
   document id = **the admin UID** → add field `email` (string) = admin email
   → Save.
3. **Firestore → Data** → collection `settings` → document id `config` →
   add these fields (adjust values to your decision; they can be changed
   later from the admin panel):

   | Field | Type | Value |
   |---|---|---|
   | `coinPer100Clicks` | number | `10` |
   | `admissionBonusCoins` | number | `200` |
   | `redeemTiers` | array | maps: `{coin: 500, off: 500}`, `{coin: 1000, off: 1200}`, `{coin: 2000, off: 3000}` |
   | `adminEmails` | array | strings: the admin email(s) |

   > `adminEmails` only controls who may **open** the admin panel UI. Real
   > write permission comes from the `admins/{uid}` doc — an email listed in
   > `adminEmails` without an `admins/{uid}` doc will see the panel but every
   > save will be denied by the rules. Always create both.

### 7. Put the site online (GitHub + Vercel)

1. Create a GitHub repository (e.g. `nsit-student-platform`) and push this
   folder's files (`index.html`, `admin.html`, `go.html`, `config.js`,
   `firestore.rules`, `README.md`) to the repo root.
2. Go to <https://vercel.com> → **Add New → Project** → import the repo.
   Framework preset: **Other**; no build command; output directory: root
   (leave default). Deploy.
3. Note the deployed domain, e.g. `nsit-student-platform.vercel.app`.

Any static host works the same way; Vercel is just the simplest.

### 8. Authorize the domain in Firebase Auth

Firebase Console → **Authentication → Settings → Authorized domains** →
**Add domain** → add your Vercel domain (e.g.
`nsit-student-platform.vercel.app`), plus any custom domain you attach later.
`localhost` is authorized by default for local testing.

### 9. Smoke test

1. Open `https://<your-domain>/admin.html`, sign in as the admin.
2. Create a batch, add a test student with a real direct link.
3. Open the student's share link `https://<your-domain>/go.html?s=<uid>` in a
   private/incognito window → you should land on the direct link, and the
   student's `totalVisits` should become 1.
4. Open the same link again in the same window → redirect still works, but
   the count stays 1 (unique per day). A different browser/incognito profile
   counts as a new visitor.
5. Open `go.html?s=invalid` → clean "link not available" page, no redirect.

---

## Day-to-day admin workflow

1. **Create a batch first** (Admin → Batches), e.g. "Batch 10". Students
   cannot be added before a batch exists.
2. **Get the Adsterra direct links.** In Adsterra, create one Direct Link per
   student (for a 10-student batch, 10 direct links) so each student's
   traffic is separated in Adsterra reports. Copy each student's link.
3. **Add each student** (Admin → Students → Add New Student): name, login
   email, password, batch, roll, **their own** Adsterra direct link, and the
   course sell link. The panel creates the login account and the
   `students/{uid}` profile; you stay signed in as admin. Give the student
   their email + password.
4. **Student shares** their personal link from the student app:
   `https://<your-domain>/go.html?s=<their-uid>` — never the raw Adsterra
   link (sharing the raw link earns no coins and cannot be counted).
5. **Admissions:** when a student brings a real admission, credit it from the
   admin panel — it adds `admissionBonusCoins` and a `coin_history` entry.
6. **Redeems:** students request a tier from their app; approve/reject in the
   admin panel and give the discount accordingly.
7. **Deactivate** a student (Active toggle) to stop their link redirecting
   and counting immediately, without deleting their history.

Changing links later: Admin → Students → Edit Links. Changing the coin rate,
admission bonus or redeem tiers: Admin → Settings (writes `settings/config`).

> **Coin-rate changes:** coins are calculated from *cumulative* visits, so
> raising `coinPer100Clicks` pays a one-time "catch-up" jump on each
> student's next counted visit, and lowering it pauses coin gains until the
> new formula catches up (coins are never taken away). A very large increase
> can also hit the rules' 1000-coins-per-visit sanity cap and make counting
> fail for high-visit students. Set the rate before launch and change it
> only in small steps.

## How `go.html` counting works

1. Reads `?s=<studentId>`; missing/malformed → message page.
2. Visitor id: `localStorage['nsit_visitor_id']`, generated as a UUID on
   first visit and reused after that.
3. Fetches `students/{uid}`. Missing, `active != true`, or no valid
   `http(s)` `directLink` → message page, no redirect, no count.
4. Starts a ~3-second fallback timer, then runs a Firestore **transaction**
   that reads the student, today's visit doc, and `settings/config`:
   - Visit doc already exists → already counted today; just redirect.
   - Otherwise → create `visits/{studentId}_{visitorId}_{today}` and update
     the student: `totalVisits + 1`; today counters reset if `todayDate` is
     not today, else increment; `weekVisits[today] + 1` (map pruned to the
     last 7 days); `coins` and `totalCoinsEarned` increase by the delta
     formula above (rate from `settings/config`, default 10).
5. Redirects with `location.replace(directLink)`. If the transaction fails
   or the 3-second timer fires first, it redirects anyway (the destination
   was already known from step 3).

The transaction makes the dedupe atomic: two simultaneous clicks from the
same browser cannot both count — one creates the visit doc, the other sees
it exists (or retries and then sees it).

## Limitations — read before launch

- **Self-clicks cannot be fully prevented client-side.** A student opening
  their own link counts once per day per browser. Clearing site data,
  incognito windows, a second phone/browser, or a VPN each look like a new
  visitor. There is no server and no IP/fingerprint check in this design, so
  treat visit counts as *indicative*, watch for abnormal spikes per student,
  and deactivate abusers. Never instruct students to click their own links —
  besides being unfair, self/incentivized clicking risks the Adsterra
  account itself.
- **Determined abuse is bounded, not eliminated.** The rules stop a student
  editing their own balance and cap one visit at +1000 coins, but someone
  scripting requests with fresh visitor UUIDs can still inflate visits/coins
  one "visit" at a time. Coins are discount points you honour manually —
  review redeem requests against Adsterra traffic before approving.
- **Coins are platform points, not cash.** Their value is whatever discount
  the redeem tiers promise; there is no automatic payout. Keep tiers at a
  level the academy can actually honour, and say so clearly to students.
- **"Today" is the visitor's local calendar day**, and `weekVisits` keeps
  only the last 7 days. `visits` docs accumulate forever (one small doc per
  counted visit) — delete old ones from the console occasionally if the
  collection grows large; deleting past days' visit docs does not affect
  counters or coins.
- **Public single-doc reads:** `students/{uid}`, `settings/config`, and
  `visits/{id}` can be read by anyone who knows the exact id (required for
  unauthenticated `go.html`). Keep sensitive fields out of these docs.
- **Adsterra policy is on you.** Students must share links honestly (real
  posts to real people). Bot, incentivized, or misleading traffic can get
  the Adsterra account banned regardless of what this code does.
