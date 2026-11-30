<div align="center">

# MikoTok

**Twitch Clip Browser, Stream/VOD Player & Gerald OS Chat PWA for CodeMiko**

[![Live App](https://img.shields.io/badge/Live_App-MikoTok-9146FF?style=flat&logo=twitch&logoColor=white)](https://meowoccino.github.io/MikoTok/)
[![Vue.js](https://img.shields.io/badge/Vue.js-3-4FC08D?style=flat&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_Edge-3ECF8E?style=flat&logo=supabase&logoColor=white)](https://supabase.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)](https://opensource.org/licenses/MIT)

</div>

## 1. Overview & Features

MikoTok (`meowoccino.github.io/MikoTok`) is a Progressive Web App (PWA) built for the CodeMiko community. It brings CodeMiko's live stream, recent VODs, over 88,000 indexed clips, and the **Gerald OS** AI chatbot into a single dark-mode web app.

* **Live App:** [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/)
* **Platforms:** Android (Chrome), iOS (Safari), and desktop browsers

### Features

1. **Twitch Clip Browser:**
   * Search, sort, and filter over 88,000 indexed CodeMiko clips by year (2020–2026) and view count.
2. **Auto-Live Stream & VOD Playback:**
   * Automatically detects when CodeMiko goes live and loads the active broadcast, or lists recent VODs when offline.
3. **Gerald OS AI Chat:**
   * Interactive AI chatbot powered by Supabase Edge Functions with simulated system telemetry (CPU, RAM, VRAM temperature) that reacts to triggered events.
4. **7TV Emote Integration (Gerald Chat):**
   * Loads global and channel-specific 7TV emotes with a picker tray for use inside Gerald OS messages.
5. **4x4 Event Grid:**
   * Trigger 16 interactive events and minigames (*Boba Spill*, *Compile UE5*, *Scuffed Suit*, *Mute Mic*, etc.) that alter Gerald's state and replies.

## 2. Support CodeMiko

* **Throne:** [throne.com/codemiko](https://throne.com/codemiko)
* **Twitch:** [twitch.tv/codemiko](https://twitch.tv/codemiko)
* **YouTube:** [youtube.com/@CodeMiko](https://youtube.com/@CodeMiko)
* **Kick:** [kick.com/codemiko](https://kick.com/codemiko)
* **Discord:** [discord.gg/codemiko](https://discord.gg/codemiko)
* **Fanfix:** [app.fanfix.io/@codeyuna](https://app.fanfix.io/@codeyuna)
* **TikTok:** [tiktok.com/@codemiko](https://tiktok.com/@codemiko)
* **X (Twitter):** [twitter.com/codemiko](https://twitter.com/codemiko)
* **Instagram:** [instagram.com/thecodemiko/](https://instagram.com/thecodemiko/)
* **Threads:** [threads.net/@thecodemiko](https://threads.net/@thecodemiko)
* **Snapchat:** [snapchat.com/add/codemiko](https://snapchat.com/add/codemiko)
* **Facebook:** [facebook.com/codemikoofficial](https://facebook.com/codemikoofficial)

## 3. Install as a PWA

MikoTok runs as a Progressive Web App and can be added to your home screen without an app store:

* **Android (Chrome):** Open [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/) in Chrome, tap the three-dot menu in the top-right corner, and select **Add to Home screen** (or **Install app**).
* **iOS (Safari):** Open [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/) in Safari, tap the **Share** button in the bottom bar, and select **Add to Home Screen**.

## 4. Architecture & Setup

MikoTok consists of two components:

1. Static frontend PWA (`index.html`, `app.js`, `styles.css`, `sw.js`) built with HTML5, CSS3, and Vue.js 3 (CDN).
2. Serverless Supabase backend using PostgreSQL, Edge Functions, and `pg_cron` jobs, connected to the Twitch Helix API, 7TV CDN, and DecAPI.

### Running Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/meowoccino/MikoTok.git](https://github.com/meowoccino/MikoTok.git)
   ```
2. Open `app.js` and configure your Supabase project credentials:
   ```javascript
   const sbClient = supabase.createClient('YOUR_SUPABASE_URL', 'YOUR_PUBLISHABLE_ANON_KEY');
   ```
3. Deploy the `gerald-chat` Supabase Edge Function to handle chat requests.
4. Open the app, tap the **MikoTok logo** in the header to open the Admin Panel, sign in, and save your Twitch API credentials.

## 5. License

MikoTok is licensed under the **MIT License**. Copyright (c) 2026 tomato_24.

> *"Maintained by tomato_24. Gerald OS is operational. Please ensure the Technician doesn't kick the primary ethernet array."*
