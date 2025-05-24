# 🧩 Database Schema Reference

A quick-reference guide to the main tables powering the EarTickle platform.

---

## 🎵 `songs`
Stores all uploaded songs.

| Column      | Type      | Description                             |
|-------------|-----------|-----------------------------------------|
| id          | uuid      | Primary key                             |
| user_id     | uuid      | Uploader (references `profiles.id`)     |
| title       | text      | Song title                              |
| artist      | text      | Artist name                             |
| genre       | text      | Optional genre tag                      |
| cover       | text      | Public URL to cover image               |
| audio       | text      | Public URL to MP3 file                  |
| created_at  | timestamp| Upload date                             |
| views       | integer   | Total views                             |
| jams        | integer   | How many users added this to JamStack   |

---

## 📚 `jamstacksongs`
Links users to the songs they’ve added to their JamStack.

| Column   | Type   | Description                   |
|----------|--------|-------------------------------|
| id       | uuid   | Primary key                   |
| user_id  | uuid   | The listener’s user ID        |
| song_id  | uuid   | References `songs.id`         |
| created_at | timestamp | (Optional) timestamp when added |

---

## 👤 `profiles`
User profiles for both fans and artists.

| Column       | Type      | Description                           |
|--------------|-----------|---------------------------------------|
| id           | uuid      | Matches Supabase auth user ID        |
| display_name | text      | Shown in UI                          |
| bio          | text      | Short user bio                       |
| avatar_url   | text      | Link to uploaded or OAuth avatar     |
| created_at   | timestamp | Optional join date                   |
| website      | text      | Optional personal website            |
| spotify      | text      | Spotify link                         |
| youtube      | text      | YouTube link                         |
| instagram    | text      | IG handle                            |
| tiktok       | text      | TikTok handle                        |
| soundcloud   | text      | SoundCloud profile                   |
| bandlab      | text      | BandLab profile                      |

---

## 💬 `reactions`
Stores emoji reactions from users to tracks (fire, sad, love, etc).

| Column   | Type   | Description                   |
|----------|--------|-------------------------------|
| id       | uuid   | Primary key                   |
| user_id  | uuid   | The reacting user             |
| song_id  | uuid   | The song they reacted to      |
| emoji    | text   | The emoji used (🔥 ❤️ 😢 🎯)      |
| created_at | timestamp | When the reaction was sent     |

---

## 🎁 `rewards` *(coming soon)*
For Tickles™ — user-to-artist micro-gifting and unlockables.

| Column       | Type      | Description                           |
|--------------|-----------|---------------------------------------|
| id           | uuid      | Primary key                           |
| sender_id    | uuid      | The user sending the Tickles          |
| receiver_id  | uuid      | The artist receiving them             |
| song_id      | uuid      | Song the Tickles are attached to      |
| amount       | integer   | Tickles count or reward value         |
| created_at   | timestamp | Time of transfer                      |

---

> 📝 Note: All tables are managed via Supabase Postgres with role-based row security in place.
