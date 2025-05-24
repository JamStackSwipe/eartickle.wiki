# 🛠 Setup Instructions

This guide will help you get EarTickle running locally or understand how it deploys to the cloud.

---

## ✅ 1. Clone the Repository

```bash
git clone https://github.com/JamStackSwipe/eartickle.git
cd eartickle
```

---

## 📆 2. Install Dependencies

```bash
npm install
```

---

## 🚀 3. Run the App

```bash
npm run dev
```

This starts the app at `http://localhost:5173` (Vite default).

---

## 🌐 Environment Variables

Create a `.env` file in the project root with the following values:

```env
REACT_APP_SUPABASE_URL=your-supabase-project-url
REACT_APP_SUPABASE_KEY=your-supabase-anon-key
```

You can find these in your [Supabase project](https://app.supabase.com/project) under Project Settings → API.

---

## ☁️ Live Deployment

EarTickle uses [Vercel](https://vercel.com/) for automatic deployment:

- Push to `main` branch → site updates
- Supabase handles:  
  - Auth (GitHub + Magic Link)  
  - Database (songs, profiles, jamstacks, rewards)  
  - File Storage (covers, MP3s, avatars)

---

## 🧠 Project Notes

- Built with React, Vite, and Tailwind CSS
- Login with GitHub or email Magic Link
- Fully responsive and mobile-first
- Audio + image files use Supabase Storage
- No local DB setup required — it's fully cloud-native

---

## 🧡 Need Help?

Check the [Wiki](https://github.com/JamStackSwipe/eartickle/wiki) for:
- File structure reference
- Branding & terminology
- Feature roadmap

Or just open an issue in the repo!
