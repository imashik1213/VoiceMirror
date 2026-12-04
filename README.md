# Voice Mirror 🎙️

**Voice Mirror** is an emotional voice translator—an AI-powered web application designed to give a voice to non-verbal individuals (such as those with autism, severe anxiety, PTSD, stroke, cerebral palsy, or selective mutism). It listens to ambient vocal expressions (like grunts, hums, cries, or repetitive noises), analyzes their acoustic properties in real-time via the browser, and generates dignified, compassionate spoken sentences.

This is not just a demo application; it is a communication tool built with care to translate sounds into human connection.

## ✨ Features

- **Real-Time Acoustic Analysis**: Uses the Web Audio API to capture vocal dynamics, measuring RMS volume, frequency distributions, emotional variability (standard deviation), silence ratios, and intensity spikes.
- **AI Emotion Translation**: Translates quantitative audio metrics into compassionate conversational context using a multi-provider strategy (integrating NVIDIA AI models and bypassing CORS via proxy).
- **Accessible & Elegant UI**: Features a beautiful, distraction-free interface built purely with HTML5, CSS3, and Vanilla JavaScript (ES2020+). No external component libraries, no npm build process. 
- **Local Proxy Server**: Includes a lightweight Node.js server (`server.js`) to seamlessly proxy API traffic, eliminate CORS restrictions, and manage API quotas smoothly.
- **Dignified Text-to-Speech**: (If enabled by browser) Provides immediate, spoken feedback of the translated emotion. 

## 🚀 Getting Started

The project is built to rely on pure browser technologies and minimal backend overhead. Follow these steps to run the application locally:

### Prerequisites
- [Node.js](https://nodejs.org/) installed on your system.
- An active API key from the supported LLM provider (NVIDIA API).

### Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/imashik1213/VoiceMirror.git
   cd VoiceMirror
   ```

2. **Start the proxy server:**
   The included Node.js server serves the static assets and proxies API calls to bypass CORS restrictions.
   ```bash
   node server.js
   ```

3. **Open the App:**
   Once the server starts running, open your web browser and navigate to:
   ```
   http://localhost:3000
   ```

4. **Usage:**
   - On the landing page, open the **Settings** or Top Bar and provide your API Key.
   - Click/tap and hold the **Record** button to let the application capture your sound.
   - Release the button to translate the sound.
   - Read or listen to the generated translation!

## 🛠️ Architecture

- `index.html`: The monolithic frontend shell. It contains the complete DOM structure, intricate CSS keyframe animations, the UI styling system, and the Vanilla JS application logic for microphone interaction and state management.
- `server.js`: A minimalistic HTTP/HTTPS Node.js proxy server. It proxies requests (i.e. to `/api/nvidia`), injects CORS headers, and serves up `index.html`.
- `VoiceMirror_GOD_PROMPT.txt`: Contains context, design requirements, UI specifications, and philosophical tenets driving the development of Voice Mirror.

## 🤝 Philosophy & Design Rules
Voice Mirror was created with the absolute rule to **never crash**, handle every network/microphone failure gracefully, use no placeholder UI elements, and avoid disrupting the user experience with native browser prompts. The aesthetic employs dynamic pulsing animations, glassmorphism, and a deeply thought-out dark/purple thematic palette (`--bg-primary: #060610`) to provide an unintimidating and calming user experience.
