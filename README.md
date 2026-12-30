# DreamChat

> A green, featherweight social chat app. Post, share a story, trade digital goods, find new people, or just talk to whoever happens to be online.

DreamChat started life as a temporary random chat and has grown into a small Instagram-style app: a public feed with posts and 24-hour stories, a profile with a bio and friends, an inbox, and private messaging with strangers or friends.

Everything still ships as **one `index.html`** (vanilla HTML, CSS and JavaScript, no framework, no build step) talking to two hosted cloud services behind it: a **managed cloud backend** for accounts and media, and a **cloud realtime data service** for presence, chat, posts, stories, friends, inboxes and unread markers. It runs on any static host.

---

## Try it

**[Open DreamChat](https://en71sad1ig.secvibecloud.com/)**

---

## Features

| Area | What you get |
| :--- | :--- |
| **Startup splash** | Two-leaf mark and the DreamChat wordmark for 3-5 seconds, randomized, on first visit and after logging out. Tap or press any key to skip. Not shown on every reload. |
| **Front page** | Account and inactivity rules, terms and guidelines expand in place. Continue stays locked until the box is ticked. |
| **Accounts** | Sign up with username, display name, password, gender and age. Log in with username and password only. Up to **3 accounts per device**, and accounts idle for **2 months** are removed automatically by a daily scheduled cleanup job. |
| **Username rules** | 5-12 characters, must start with a letter, letters and digits only, unique (case-insensitive). Permanent once chosen. |
| **Display name** | Changeable once every **7 days** (enforced server-side, with the wait time shown in the app). |
| **Home feed** | Public posts with a stories rail on top: your own first, then friends, then everyone else. Like, comment, delete your own post. Shows "No posts available" / "No stories available" when empty. |
| **Stories** | 24-hour lifetime, full-screen viewer, tap right for the next story and left for the previous one, heart reaction only. A reaction lands in the owner's inbox. |
| **Composer** | The `+` tab lets you pick a photo or take one with the camera, add overlay text, and post. Stories have their own `+` in the rail. |
| **Profile** | Avatar, display name, `@username`, bio and your posts. On someone else's profile: **Add friend** and **Chat**. On your own: **Edit** (avatar and bio) and no chat button. |
| **Friends** | Adding someone sends a **request**. They see it in their inbox with **Add** and **Decline**. Accepting makes both of you friends and tells the requester. Declining is silent - the other person is not notified. |
| **Inbox** | Friend requests, "you are now friends with ..." notices, story and post likes, and reports. Entries can be deleted so the inbox does not pile up. |
| **Report a problem** | Title plus description, delivered straight to the owner inbox (`OwnerDev1`). One-way: the report inbox is not a chat. |
| **Chat** | Private one-to-one messaging with anyone online, friends or strangers. Online indicators, unread red dot on an avatar and on the chat tab, small timestamps, and `Sent` / `Delivered` ticks. |
| **24-hour chat expiry** | Chats with non-friends are locked and marked expired 24 hours after the last message. Adding someone as a friend keeps the chat permanently. |
| **Change user** | Switch between the accounts saved on this device without logging out. A small "save password" checkbox after sign-in lets you skip the password on future switches; leave it unticked and you are asked every time. |
| **Appearance** | Light and dark themes with a smooth transition. The theme is remembered on the device. |
| **Media** | Photos (`JPG`, `PNG`, `WEBP`) and videos (`MP4`, `WEBM`), **10 MB** maximum, with a preview, upload progress bar and cancel button. |
| **Layout** | Mobile-first: five-tab bottom bar, horizontal stories rail, `dvh` sizing for the mobile keyboard, safe-area padding, no horizontal scrolling. Respects `prefers-reduced-motion`. |

---

## How it works

| Part | Where it runs | What it does |
| :--- | :--- | :--- |
| **Accounts** | Cloud backend service + private storage bucket | Registration, login, username and password validation, the 3-accounts-per-device cap, the 7-day display-name cooldown, the 2-month inactivity cleanup. Passwords are stored **salted and hashed** (SHA-256) and are never sent back to the browser. |
| **Media** | Cloud backend service + managed media storage | `uploadMedia` takes base64, validates MIME type and size, stores the file and returns a direct URL. `deleteMedia` removes it when you delete your own post. |
| **Presence** | Realtime data service, `online_users` | Who is online right now, cleaned up with `onDisconnect()` so a closed tab disappears. |
| **Chat** | Realtime data service, `chats/<room>` | Messages, `lastActivity` (server timestamp), `deliveredAt` for the tick. |
| **Posts and stories** | Realtime data service, `posts`, `stories`, `comments` | Feed data plus likes and comments. |
| **Friends and inbox** | Realtime data service, `friends`, `friend_requests`, `inbox`, `unread` | Request and accept flow, notifications, unread dots. |
| **Session** | `localStorage` (`dreamchat.*`) | Signed-in account, device id, device account list, optional saved passwords, splash flag, expiry-guide flag. Nothing else. |

### Why two services

It was a deliberate choice to keep the account system and the media on a self-managed cloud backend that you control, with no plan upgrade and no extra vendor for the parts that only need request/response. Everything that needs live push - presence, chat, inboxes, unread dots - runs on a managed realtime data service, because a request/response endpoint cannot push.

The trade-off is honest and worth stating: the realtime data service sees every visitor as an anonymous session, so its access rules cannot prove which DreamChat account is writing. This is a simple login system, not a verified one - no email confirmation, no password reset. It is fine for a small community; it would need real account-backed tokens before opening to a large or hostile audience.

---

## What is not finished yet

Kept here rather than hidden, so nothing is oversold:

1. **Post and story privacy.** The data model has a `privacy` field and the feed already filters `friends`-only posts, but the composer only creates `public` items. There is no toggle in the UI yet.
2. **Expired stories are hidden, not deleted.** Stories older than 24 hours are filtered out on the client, so nobody sees them. Nothing yet removes the record from the data store or the file from media storage.
3. **Deleting expired non-friend chats** relies on the scheduled cleanup job, and the version bundled in `firebase/functions` predates friends and media storage. Until it is updated, the 24-hour lock is enforced in the UI but the rows are not purged.
4. **Video on iPhone.** The media storage download link does not reliably support byte-range requests, which iOS Safari requires for video playback. Photos play fine everywhere; videos may fail on iPhone specifically.
5. **Media links are public to anyone holding the URL** (files are served to "anyone with a link"). Hiding a post does not unshare the file.

---

## Project layout

```
index.html                  The entire app: markup, styles and logic in one file
apps-script/Code.gs         Accounts and media backend (serverless cloud runtime)
scripts/build.mjs           Copies index.html to dist/ and generates the source viewers
tests/apps-script.test.mjs  Runs the account backend against fakes (19 tests)
tests/smoke.mjs             Boots index.html in jsdom and walks the main flow
tests/flow.mjs              Friend requests, inbox and unread dot (19 checks)
docs/SETUP.md               Notes from the earlier temporary-chat build
firebase/                   Rules and cleanup function from the earlier build
cleanup/run.js              Standalone cleanup runner from the earlier build
```

`docs/SETUP.md`, `firebase/` and `cleanup/` describe the previous architecture (temporary identities, separate media storage). They are kept for reference and do not match this version.

---

## Setup

### 1. Deploy the backend service

1. Open the backend project in your cloud console.
2. Replace the whole script with `apps-script/Code.gs` and save.
3. Run `cleanupInactiveAccounts` once from the editor and approve the storage prompt. This creates the private `DreamChat Accounts` folder.
4. **Triggers** -> Add trigger -> `cleanupInactiveAccounts` -> Time-driven -> Day timer. Without this, idle accounts are never removed.
5. **Deploy** -> Manage deployments -> edit the existing deployment -> New version. The `/exec` URL stays the same.

### 2. Point the page at it

`GAS_URL` in `index.html` must match your backend deployment URL.

### 3. Register the owner account

Reports are written to `inbox/ownerdev1`, and `OWNER_USERNAME` in `index.html` controls that name. `ownerdev1` is also listed in `CONFIG.RESERVED_USERNAMES` in the backend, so nobody can take it - which also means you cannot register it through the app until you remove it from that list, or change `OWNER_USERNAME` to the username you actually use.

### 4. Realtime data service

The page uses anonymous sessions plus the realtime data service. In the cloud console:

- **Authentication** -> enable **Anonymous**.
- Publish rules for the database. The rules must be permissive enough for anonymous sessions to read the feed, and should at minimum keep the app's data shapes intact.

### 5. Publish

Copy `index.html` to the root of your site - any static host serves it as-is, no build step required.

---

## Tests

```bash
npm test          # Backend tests, smoke test, flow test
npm run test:gs   # Backend only (19 tests)
npm run test:smoke
npm run test:flow # friend requests, inbox, unread dot (19 checks)
npm run build     # copies index.html into dist/ and generates source viewers
```

The legacy suite from the previous architecture is kept under `npm run test:legacy` and is expected to fail against this build.

**What has not been tested:** nothing has been run against the live production services. All tests use fakes. Real media uploads, iOS video playback, the daily trigger and multi-device behaviour are unverified.

---

## Before you post or trade

> **Disclaimer:** You are responsible for your own behaviour and interactions on DreamChat. Cyberbullying, harassment, sexual harassment and other abusive or inappropriate behaviour are not allowed. DreamChat does not review or control what people post, and the operator is not responsible for misuse of the platform - including scams, chargebacks, disputes, third-party terms violations or illegal activity committed by users. Trade at your own risk, double-check proof, and verify everything before completing a swap. Nothing here removes rights you have under the law that applies to you.
