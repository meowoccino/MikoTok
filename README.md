<div align="center">

<img src="logo.png" alt="MikoTok" width="96" />

# MikoTok

**Mobile-first Twitch clip browser, live stream & VOD player, and Gerald OS AI chat PWA for the CodeMiko community.**

[![Live App](https://img.shields.io/badge/Live_App-MikoTok-9146FF?style=flat&logo=twitch&logoColor=white)](https://meowoccino.github.io/MikoTok/)
[![Vue.js](https://img.shields.io/badge/Vue.js-3-4FC08D?style=flat&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_Edge-3ECF8E?style=flat&logo=supabase&logoColor=white)](https://supabase.com/)
[![PWA](https://img.shields.io/badge/Platform-PWA_(Android_%26_iOS)-4285F4?style=flat&logo=googlechrome&logoColor=white)](https://meowoccino.github.io/MikoTok/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)](https://opensource.org/licenses/MIT)

</div>

---

## 1. Overview & Features

MikoTok (`meowoccino.github.io/MikoTok`) is a lightweight, serverless Progressive Web App built for mobile browsers. It brings CodeMiko's live stream, recent VODs, over 88,000 indexed clips, and an interactive **Gerald OS** AI chat into a single dark-mode interface.

* **Twitch Clip Browser:** Search, sort, and filter 88,000+ indexed CodeMiko clips by year (2020–2026) and view count, featuring a highlighted **Clip of the Day** and native mobile scrolling.
* **Auto-Live Stream & VODs:** Automatically detects when CodeMiko goes live to load the active broadcast, or lets you browse and play recent VODs when offline.
* **Gerald OS AI Chat:** Interactive AI chatbot powered by Supabase Edge Functions featuring simulated system telemetry (CPU, memory, VRAM temperature) and dynamic prompt reactions.
* **7TV Emote Integration (Gerald Chat):** Fetches global and channel-specific 7TV emotes with a built-in emote picker tray for use inside Gerald OS conversations.
* **4x4 Event Grid:** Trigger 16 interactive events and minigames (such as *Boba Spill*, *Compile UE5*, *Scuffed Suit*, and *Mute Mic*) that dynamically override Gerald's state and responses.

---

## 2. Install as a PWA

MikoTok installs directly to your home screen without an app store:

* **Android (Chrome):** Open [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/) in Chrome, tap the three-dot menu in the top-right corner, and select **Add to Home screen** (or **Install app**).
* **iOS (Safari):** Open [meowoccino.github.io/MikoTok](https://meowoccino.github.io/MikoTok/) in Safari, tap the **Share** icon in the bottom bar, and select **Add to Home Screen**.

---

## 3. Tech Stack

* **Frontend:** HTML5, CSS3, Vue.js 3 (CDN)
* **Backend & Database:** Supabase (PostgreSQL, Edge Functions, `pg_cron` scheduled jobs)
* **External APIs:** Twitch Helix API, 7TV CDN, DecAPI

---

## 4. Local Setup

1. Clone the repository:
   ```bash
   git clone [https://github.com/meowoccino/MikoTok.git](https://github.com/meowoccino/MikoTok.git)
   ```
2. Open `app.js` and set your Supabase project URL and anon key:
   ```javascript
   const sbClient = supabase.createClient('YOUR_SUPABASE_URL', 'YOUR_PUBLISHABLE_ANON_KEY');
   ```
3. Deploy the `gerald-chat` Supabase Edge Function to handle AI chat completions.
4. Open the app, tap the **MikoTok logo** in the header to open the Admin Panel, sign in, and save your Twitch API credentials.

---

## 5. Official CodeMiko Channels

* **Twitch:** [twitch.tv/codemiko](https://www.twitch.tv/codemiko)
* **YouTube:** [youtube.com/@CodeMiko](https://www.youtube.com/@CodeMiko)
* **Kick:** [kick.com/codemiko](https://kick.com/codemiko)
* **Discord:** [discord.gg/codemiko](https://discord.gg/codemiko)
* **Throne:** [throne.com/codemiko](https://throne.com/codemiko)
* **X (Twitter):** [twitter.com/codemiko](
