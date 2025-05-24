# File & Component Map

Here’s what each main file in the project does and how it connects:

| File                           | Purpose                                                       |
|--------------------------------|---------------------------------------------------------------|
| `App.js`                       | Main router and route layout handler                          |
| `supabase.js`                  | Configures Supabase client instance                          |
| `components/AuthProvider.js`   | Global user context (who’s logged in)                        |
| `screens/LoginScreen.js`       | Handles GitHub and Magic Link login                          |
| `screens/ProfileScreen.js`     | User’s profile (avatar, bio, uploads, stats)                 |
| `screens/SwipeScreen.js`       | Discovery screen — swipes and reactions                      |
| `screens/MyJamsScreen.js`      | Shows songs the user has saved (added to their JamStack)     |
| `screens/UploadScreen.js`      | UI to upload new songs (cover, audio, artist info)           |
| `screens/JamStackScreen.js`    | Shuffle player that plays from the user’s saved JamStack     |
| `screens/RewardsScreen.js`     | (Planned) — View and redeem earned Tickles                   |
