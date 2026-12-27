ORB EDU 1.1 — Gamified learning platform
Thesis project by Zhahanger Yerzhan
=========================================

WHAT THIS IS
A complete, installable web app (Progressive Web App). It runs in any modern
browser on phone, tablet or computer, can be added to the home screen like a
native app, and works offline after the first visit. Sound effects are
generated live with the Web Audio API, so there are no audio files.

FILES
  index.html              the whole app (HTML + CSS + JavaScript)
  manifest.json           app name, colours and icons for installing
  sw.js                   service worker: offline support
  icon-*.png              app icons

QUICK START (on your computer)
  Double-click index.html. Everything works except installing and offline mode,
  which need a web address (see below).

GET A PUBLIC LINK (free, about 2 minutes) — to send to your professor
  Option A: Netlify Drop
    1. Go to https://app.netlify.com/drop
    2. Drag this whole folder onto the page.
    3. You get a link like https://orb-edu-xyz.netlify.app  — share it.
  Option B: GitHub Pages
    1. Create a new public repository and upload these files.
    2. Settings > Pages > Branch: main > Save.
    3. Your link: https://<username>.github.io/<repository>/

INSTALL ON A PHONE
  Android (Chrome): open the link > menu (three dots) > "Install app".
  iPhone (Safari): open the link > Share > "Add to Home Screen".

ACCOUNTS
  Demo account:  username  demo    password  orbedu   (level 3, some progress)
  Or create your own account with Sign up. Accounts and progress are stored on
  the device (localStorage). Each browser/device keeps its own accounts.

FEATURES
  - Splash, Log in, Sign up (with validation), Forgot password, Remember me
  - Home: level, XP bar, gold, daily reward with streaks (resets 9 am),
    3 daily tasks with claimable rewards, Let's Battle!, top leaders
  - Quests: search, subject filter, 6 quests (Python Basics, UI/UX Design,
    Adobe InDesign, Design in Arts, Data Structures, Colour Theory), each with
    3 lessons and a 5-question quiz; pass with 4/5; replays give 25% XP
  - Online battle: matchmaking, then a live duel against another player
    (simulated) who answers questions, attacks, defends and heals on their own;
    rating, wins and losses on the battle screen
  - Battle: 3 opponents unlocked by level (Quiz Golem, Shadow Wizard,
    Stone Dragon); 20-second question timer; correct answer +5 stamina,
    fast answer +2; Attack / Defend / Heal; critical hits; victory and defeat
  - XP and levels as in the Unity GameManager: 1000 XP to level 2, then x1.2
  - Reward Store: tangible rewards create voucher codes; digital items
    (profile frame, golden aura, night-sky theme) can be equipped;
    XP Booster gives +50% XP for 24 hours
  - Character customization: 5 classes x Head / Body / Weapon;
    Astrologer unlocks at level 2, Witch at 3, Paladin at 4
  - 11 achievements with gold rewards, weekly leaderboard
  - Settings: sound effects, volume, background music, vibration,
    reset progress, log out
  - Sound effects on every tap and event: navigation, correct/wrong answers,
    coins, purchases, level up, achievements, attack, block, heal, timer
    ticks, victory and defeat

CUSTOMISING CONTENT
  Quests and questions live in index.html in the QUESTS and GENERAL arrays.
  Store items are in ITEMS, achievements in ACH, opponents in ENEMIES.
