# J.A.R.V.I.S 🤖
**Just A Rather Very Intelligent System**

A full-stack, browser-based AI assistant modeled after Tony Stark's J.A.R.V.I.S. Built with HTML, CSS, and vanilla JavaScript, it integrates Google's **Gemini 2.0 Flash AI** alongside real-time web modules and voice capabilities.

![JARVIS UI](jarvis_avatar.png)

## ✨ Core Capabilities

- **🧠 True Intelligence (Gemini AI)**: Full conversational memory, context awareness, and natural dialogue powered by the Gemini API.
- **🎤 Voice Input & Output**: Talk to JARVIS using your microphone (Web Speech API) and hear him respond with a synthesized British voice.
- **📰 Live News Briefing**: Real-time RSS feeds parsed instantly from BBC and NDTV (Tech, Sports, Markets, World, India).
- **🌦️ Weather Systems**: Live global weather conditions and 3-day forecasting.
- **⚽ FIFA 2026 Live Data**: Real-time scores, standings, and match data for the World Cup.
- **📈 Market Intelligence**: Live stock data, NIFTY 50, Sensex, and global market trackers.
- **💻 Dev Lab**: Built-in developer toolkit simulating code generation, debugging, and review environments.

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/dharman-git/jarvis.git
   cd jarvis
   ```
2. Open `index.html` in any modern browser (Chrome/Edge recommended for full voice support).
3. The local dashboard will boot up immediately.

## ⚙️ AI Setup (To unlock the Gemini Brain)

JARVIS runs in a limited "Local Mode" by default. To unlock his full conversational AI:

1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey) and generate a **FREE API Key**.
2. Open JARVIS in your browser and click the **⚙ (Gear Icon)** in the top right.
3. Paste your API Key and click **SAVE KEY**.
4. Click **✓ TEST** to verify the connection.

*Note: Your API key is stored locally in your browser's `localStorage` and optionally in `config.js`. It is NEVER uploaded to any servers. The `.gitignore` is configured to keep `config.js` completely out of version control.*

## 🛠️ Built With
- **Frontend**: HTML5, CSS3 (Custom Stark Industries styling), Vanilla JavaScript
- **AI Core**: Google Gemini REST API (`gemini-2.0-flash`)
- **Voice**: Web Speech Recognition API & Speech Synthesis API
- **Live Data APIs**: `wttr.in` (Weather), `rss2json` (News parsing)

---
*Created as a personal AI assistant project.*
