# 📘 EarTickle Page Map

This document outlines the purpose and functionality of each major page or route in the EarTickle app.

---

### `/` — **Swipe Screen**

* Core discovery experience for users
* Swipe through songs to like, skip, or gift Tickles
* Uses full `SongCard`

### `/charts` — **Charts Screen**

* Displays top trending songs
* Pulls reaction stats to rank tracks
* Uses full `SongCard`

### `/stacker` — **Stacker Screen**

* Plays user's JamStack in autoplay mode
* Pulls songs from `jamstacksongs`
* Auto-skips to next song when track ends
* Uses full `SongCard`

### `/profile` — **Profile Screen**

* User profile with editable avatar, bio, and uploaded songs
* Displays Tickles balance, received/gifted tickles
* Collapsible "My Jam Stack" section with actions

### `/tickles` — **Tickles Screen** (formerly Rewards)

* Shows user's Tickle balance and transaction history
* Allows purchasing Tickles and viewing past gifts

### `/settings` — **Settings Page**

* Connect Stripe for artists
* Edit extended user settings and manage account

---

## Deprecated / Removed Pages

### `/myjams`

* ❌ Merged into Profile page under "My Jam Stack"
* Deleted from routes and codebase (as of June 1, 2025)

---

### 🔧 Still To Do

* `/discover` (if we reintroduce genre-based discovery)
* `/upload` artist shortcut (optional UI refinement)

---

Use this doc for onboarding, refactoring, and planning. Add to it anytime new routes are created or removed!
