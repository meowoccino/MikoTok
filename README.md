# MikoTok

Mobile-first Progressive Web App (PWA) built for the CodeMiko community. Combines live Twitch stream and VOD playback, a searchable Twitch clip browser, and an interactive AI chat interface (**Gerald OS**) with 7TV emote support.

**Live App:** [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/)

---

## 1. Features

* **Twitch Clip Browser:** Browse and filter over 88,000 indexed CodeMiko Twitch clips by year and view count, featuring a highlighted Clip of the Day.
* **Auto-Live Stream & VODs:** Automatically detects when CodeMiko goes live to load the active broadcast, or lets you browse recent VODs when offline.
* **Gerald OS AI Chat:** Interactive AI chatbot powered by Supabase Edge Functions with live simulated system telemetry (CPU, memory, VRAM temperature) and dynamic prompt reactions.
* **7TV Emote Integration (Gerald Chat):** Fetches global and channel-specific 7TV emotes with an integrated picker tray for use inside Gerald OS conversations.
* **4x4 Event Grid:** Trigger 16 interactive events and minigames (such as *Boba Spill*, *Compile UE5*, *Scuffed Suit*, and *Mute Mic*) that dynamically alter Gerald's state and responses.

---

## 2. Install as a PWA

MikoTok runs as a Progressive Web App and can be added directly to your mobile home screen:

* **Android (Chrome):** Open the app link in Chrome, tap the three-dot menu in the top-right corner, and select **Add to Home screen** (or **Install app**).
* **iOS (Safari):** Open the app link in Safari, tap the **Share** button in the bottom bar, and select **Add to Home Screen**.

---

## 3. Tech Stack

* **Frontend:** HTML5, CSS3, Vue.js 3 (CDN)
* **Backend & Database:** Supabase (PostgreSQL, Edge Functions, `pg_cron`)
* **External APIs:** Twitch Helix API, 7TV CDN, DecAPI

---

## 4. Local Setup

1. Clone the repository:
   ```bash
   git clone [https://github.com/meowoccino/MikoTok.git](https://github.com/meowoccino/MikoTok.git)
   ```
2. Open `app.js` and configure your Supabase project credentials:
   ```javascript
   const sbClient = supabase.createClient('YOUR_SUPABASE_URL', 'YOUR_PUBLISHABLE_ANON_KEY');
   ```
3. Deploy the `gerald-chat` Supabase Edge Function to handle AI chat requests.
4. Open the app, tap the **MikoTok logo** in the header to open the Admin Panel, sign in, and enter your Twitch API credentials.

---

## 5. Official CodeMiko Channels

* **Twitch:** [twitch.tv/codemiko](https://www.twitch.tv/codemiko)
* **YouTube:** [youtube.com/@CodeMiko](https://www.youtube.com/@CodeMiko)
* **Kick:** [kick.com/codemiko](https://kick.com/codemiko)
* **Discord:** [discord.gg/codemiko](https://discord.gg/codemiko)
* **Throne:** [throne.com/codemiko](https://throne.com/codemiko)
* **X (Twitter):** [twitter.com/codemiko](https://twitter.com/codemiko)
* **TikTok:** [tiktok.com/@codemiko](https://www.tiktok.com/@codemiko)
* **Instagram:** [instagram.com/thecodemiko](https://www.instagram.com/thecodemiko/)
* **Threads:** [threads.net/@thecodemiko](https://www.threads.net/@thecodemiko)
* **Fanfix:** [app.fanfix.io/@codeyuna](https://app.fanfix.io/@codeyuna)
* **Snapchat:** [snapchat.com/add/codemiko](https://www.snapchat.com/add/codemiko)
* **Facebook:** [facebook.com/codemikoofficial](https://www.facebook.com/codemikoofficial)

---

## 6. License

Licensed under the **MIT License**. Copyright (c) 2026 tomato_24. See `LICENSE` or the repository header for full terms.
