# MikoTok

**Twitch Clip Browser, Stream/VOD Player & Gerald OS Chat PWA for CodeMiko**

[![Live App](https://img.shields.io/badge/Live_App-MikoTok-9146FF?style=flat&logo=twitch&logoColor=white)](https://meowoccino.github.io/MikoTok/)
[![Vue.js](https://img.shields.io/badge/Vue.js-3-4FC08D?style=flat&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_Edge-3ECF8E?style=flat&logo=supabase&logoColor=white)](https://supabase.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)](https://opensource.org/licenses/MIT)

---

## 1. Overview & Features

MikoTok (`meowoccino.github.io/MikoTok`) is a Progressive Web App (PWA) built for the CodeMiko community. It combines a searchable archive of over 88,000 Twitch clips, live stream and VOD playback, and an AI chatbot (**Gerald OS**) with 7TV emote support in a single dark-mode web app.

* **Live App:** [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/)
* **Platforms:** Android (Chrome), iOS (Safari), and desktop browsers

### Features

1. **Twitch Clip Browser:**
   * Browse, search, and sort 88,000+ indexed CodeMiko Twitch clips.
   * Filter by year (2020–2026) and view count, with a highlighted **Clip of the Day** at the top.
2. **Auto-Live Stream & VOD Playback:**
   * Automatically detects when CodeMiko goes live and loads the active broadcast.
   * Lists recent VODs for playback when the channel is offline.
3. **Gerald OS AI Chat:**
   * Interactive AI chatbot powered by Supabase Edge Functions.
   * Displays simulated system telemetry (CPU, memory, VRAM temperature) and changes mood/responses based on triggered app events.
4. **7TV Emote Integration (Gerald Chat):**
   * Fetches global and channel-specific 7TV emotes with a picker tray for use inside Gerald OS conversations.
5. **4x4 Event Grid:**
   * Trigger 16 interactive events and minigames (such as *Boba Spill*, *Compile UE5*, *Scuffed Suit*, and *Mute Mic*) that alter Gerald's state and replies.

---

## 2. Support CodeMiko

* 🎁 **Throne:** [throne.com/codemiko](https://throne.com/codemiko) (Pinned)
* 🔮 **Twitch:** [twitch.tv/codemiko](https://twitch.tv/codemiko)
* 🎥 **YouTube:** [youtube.com/@CodeMiko](https://youtube.com/@CodeMiko)
* 💚 **Kick:** [kick.com/codemiko](https://kick.com/codemiko)
* 💬 **Discord:** [discord.gg/codemiko](https://discord.gg/codemiko)
* 🦋 **Fanfix:** [app.fanfix.io/@codeyuna](https://app.fanfix.io/@codeyuna)
* 🖤 **TikTok:** [tiktok.com/@codemiko](https://tiktok.com/@codemiko)
* 🐦 **X (Twitter):** [twitter.com/codemiko](https://twitter.com/codemiko)
* 📸 **Instagram:** [instagram.com/thecodemiko/](https://instagram.com/thecodemiko/)
* 🧵 **Threads:** [threads.net/@thecodemiko](https://threads.net/@thecodemiko)
* 💛 **Snapchat:** [snapchat.com/add/codemiko](https://snapchat.com/add/codemiko)
* 💙 **Facebook:** [facebook.com/codemikoofficial](https://facebook.com/codemikoofficial)

---

## 3. Install as a PWA

MikoTok runs as a Progressive Web App and can be added to your home screen without an app store:

* **Android (Chrome):** Open [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/) in Chrome, tap the three-dot menu in the top-right corner, and select **Add to Home screen** (or **Install app**).
* **iOS (Safari):** Open [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/) in Safari, tap the **Share** button in the bottom bar, and select **Add to Home Screen**.

---

## 4. Architecture & Local Setup

### Tech Stack

* **Frontend:** HTML5, CSS3, Vue.js 3 (CDN)
* **Backend & Database:** Supabase (PostgreSQL, Edge Functions, `pg_cron` jobs)
* **External APIs:** Twitch Helix API, 7TV CDN, DecAPI

### Running Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/meowoccino/MikoTok.git](https://github.com/meowoccino/MikoTok.git)
   ```
2. Open `app.js` and configure your Supabase project URL and anon key:
   ```javascript
   const sbClient = supabase.createClient('YOUR_SUPABASE_URL', 'YOUR_PUBLISHABLE_ANON_KEY');
   ```
3. Deploy the `gerald-chat` Supabase Edge Function to handle AI chat requests.
4. Open the app, tap the **MikoTok logo** in the header to open the Admin Panel, sign in, and save your Twitch API credentials.

---

## 5. License

MikoTok is licensed under the **MIT License**. Copyright (c) 2026 tomato_24.
