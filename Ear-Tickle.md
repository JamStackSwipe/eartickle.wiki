# 🎧 EarTickle – Project Overview

EarTickle is a music discovery and rewards platform where users can:
- Swipe through original songs
- Build a personal JamStack™
- Send virtual gifts called Tickles™

---

## 🔧 Stack

- **Frontend**: React + Vite
- **Backend**: Supabase (Auth, DB, Storage)
- **UI**: Tailwind CSS
- **Hosting**: Vercel + GitHub

---

## 📁 Supabase Tables

- `songs`: Title, artist, mp3_url, cover_url, user_id
- `jamstacksongs`: Links user_id and song_id, ordered
- `rewards`: Tickles sent from one user to another
- `profiles`: Basic user info

---

## 📦 Storage Buckets

- `covers`: PNG/JPG album art
- `mp3s`: Uploaded audio files

---

## 🔐 Auth Flow

- GitHub + Email magic link
- `AuthProvider.js` handles session, redirects, and state

---

## 🎁 Tickles System

- Each "Tickle" is a unit of appreciation or gift
- Users can earn and give Tickles
- `/rewards` page shows stats

---

## ✅ Current Screens

- `/login` – GitHub & Email login
- `/profile` – User stats & links
- `/upload` – Add songs with cover + mp3
- `/swipe` – Discover music
- `/jamstack` – Your stacked songs
- `/rewards` – Tickles sent & received

---

## 💡 Future Plans

- Add Google/Spotify login
- Enable Tickles from swipe screen
- Build JamStack sharing and licensing
- Create a Tickle™ sound when sending/receiving a gift
