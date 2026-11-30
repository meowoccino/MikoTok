<div align="center">

# MikoTok

**Twitch clip browser, live stream/VOD player, and Gerald OS chat web app for the CodeMiko community.**

[![Live App](https://img.shields.io/badge/Live_App-MikoTok-9146FF?style=flat&logo=twitch&logoColor=white)](https://meowoccino.github.io/MikoTok/)
[![Vue.js](https://img.shields.io/badge/Vue.js-3-4FC08D?style=flat&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_Edge-3ECF8E?style=flat&logo=supabase&logoColor=white)](https://supabase.com/)
[![PWA](https://img.shields.io/badge/Platform-PWA_(Android_%26_iOS)-4285F4?style=flat&logo=googlechrome&logoColor=white)](https://meowoccino.github.io/MikoTok/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)](https://opensource.org/licenses/MIT)

</div>

---

## 1. Overview & Features

MikoTok (`meowoccino.github.io/MikoTok`) is a Progressive Web App (PWA) designed for phone screens. It puts CodeMiko's live stream, recent VODs, 88,000+ indexed clips, and the **Gerald OS** AI chatbot in one place.

* **Twitch Clip Browser:** Search, sort, and filter over 88,000 indexed CodeMiko clips by year (2020–2026) and view count, with a highlighted **Clip of the Day**.
* **Live Stream & VODs:** Switches to the live broadcast automatically when CodeMiko goes live, or lists recent VODs when offline.
* **Gerald OS Chat:** AI chatbot powered by Supabase Edge Functions with simulated hardware stats (CPU, RAM, VRAM temp) that reacts to triggered events.
* **7TV Emotes (Gerald Chat):** Loads global and channel 7TV emotes with a picker tray for Gerald OS messages.
* **4x4 Event Grid:** 16 triggerable events and minigames (*Boba Spill*, *Compile UE5*, *Scuffed Suit*, *Mute Mic*, etc.) that change Gerald's mood and replies.

---

## 2. Install as a PWA

* **Android (Chrome):** Open [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/) in Chrome, tap the three-dot menu in the top-right corner, and tap **Add to Home screen** (or **Install app**).
* **iOS (Safari):** Open [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/) in Safari, tap the **Share** button at the bottom, and tap **Add to Home Screen**.

---

## 3. Tech Stack

* **Frontend:** HTML5, CSS3, Vue.js 3 (CDN)
* **Backend & Database:** Supabase (PostgreSQL, Edge Functions, `pg_cron` jobs)
* **APIs:** Twitch Helix API, 7TV CDN, DecAPI

---

## 4. Local Setup

1. Clone the repository:
   ```bash
   git clone [https://github.com/meowoccino/MikoTok.git](https://github.com/meowoccino/MikoTok.git)
   ```
2. Open `app.js` and add your Supabase URL and anon key:
   ```javascript
   const sbClient = supabase.createClient('YOUR_SUPABASE_URL', 'YOUR_PUBLISHABLE_ANON_KEY');
   ```
3. Deploy the `gerald-chat` Supabase Edge Function to handle chat requests.
4. Open the app, tap the **MikoTok logo** in the header to open the Admin Panel, sign in, and save your Twitch API credentials.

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

MIT License — Copyright (c) 2026 tomato_24.
