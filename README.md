# Under the Sea

Under the Sea is an interactive scroller website created in advocacy of SDG 14: Life Below Water. The website takes users below the surface to explore the vastness of the Pacific Ocean, its layers, and the sea creatures, fish, and aquatic plants that dwell beneath it. Along the way, it teaches users how to protect marine life and encourages them to conserve the oceans around them, with a special focus on Cebu, Philippines.

This website was created in fulfillment of the GE-FEL-AIS (Artificial Intelligence in Society - General Free Elective) course at the University of San Carlos. This web project was developed using Artificial Intelligence (AI).

* **Course:** GE-FEL-AIS - Artificial Intelligence in Society
* **Instructor:** Ms. Karen Kim Tan
* **Semester:** 1st Semester, AY 2026-2027
* **Live Demo:** [Under the Sea](https://underthesea.dcism.org)

---

## Table of Contents
* [Features](#features)
* [Screenshots](#screenshots)
* [Tech Stack](#tech-stack)
* [Getting Started](#getting-started)
* [Project Structure](#project-structure)
* [Team Members](#team-members)
* [Acknowledgments](#acknowledgments)

---

## Features  **(ADD MORE WHERE NEEDED)**
* **Interactive Ocean Scroller:** Users scroll down the page to dive through the different zones of the ocean, starting with an introduction to SDG 14 and an invitation to "start a dive".
* **Multiple Biomes:** Users can use the arrow buttons at the sides of the screen to switch between the Deep Ocean, Coral Reef, and Polar Seas biomes. Each biome has its own background, color scheme, information, animals, games, and actionable steps.
* **Ocean Cleanup Challenge:** Users identify and select trash from a collection of items. The game then explains how each piece of garbage harms marine life and the environment.
* **Quizzes:** Each biome features a five-question quiz based on what the user has just explored, with immediate feedback after every answer.
* **AI-Powered Chatbot:** Each biome has a mascot (Cobalt, Ollie, and Floe) that users can chat with. The chatbot is powered by Google Gemini and is limited to ocean-related and Cebu-related topics, so questions outside these topics are politely redirected.
* **Sources and Progress:** Scientifically-backed sources are listed in the footer of the page for further research on SDG 14, marine life, and ecosystems around the world. Users can also learn more about the SDG and track their exploration through the options in the header.
* **Accessibility:** Navigation supports keyboard use, and animations respect reduced-motion preferences.

---

## Screenshots **(ADD SCREENSHOTS)**

| Home Page |
| :---: |
| *(Add screenshot here)* |
| Ocean Zones |
| *(Add screenshot here)* |
| Ocean Cleanup Challenge |
| *(Add screenshot here)* |
| Coral Reef and Polar Seas Biomes |
| *(Add screenshot here)* |
| Mascot Chatbot |
| *(Add screenshot here)* |
| Quiz |
| *(Add screenshot here)* |

---

## Tech Stack
* **Frontend:**
   * HTML5 (semantic page structure)
   * CSS (responsive layout, pixel-art presentation, and biome color schemes)
   * Vanilla JavaScript (scroll behavior, biome navigation, games, quizzes, and chatbot interface)
   * Custom pixel font (`dive-pixel.ttf`)
* **Backend:** Node.js (built-in `http` module, serving the `public/` folder and the `/api/chat` endpoint)
* **AI:**
   * Google AI Studio (API key and prompt development)
   * Google Gemini (`gemini-3.5-flash-lite`) through the `@google/genai` SDK
* **Configuration:** `dotenv` (loads the API key from the `.env` file)
* **Deployment:**
   * Local development with Node.js and npm

---

## Getting Started

Follow these instructions to run a local copy of the project on your machine for grading or testing.

### Prerequisites
Make sure you have the following installed:
* [Node.js](https://nodejs.org) (v18 or higher) **(TO BE CHECKED BY US)**
* [Git](https://git-scm.com)
* A [Google AI Studio API key](https://aistudio.google.com/apikey)

### Installation
1. **Clone the repository:**
   ```bash
   git clone https://github.com/kentandrew-ro/AIS-Under_The_Sea.git
   ```
2. **Navigate to the project folder:**
   ```bash
   cd AIS-Under_The_Sea
   ```
3. **Install dependencies:**
   ```bash
   npm install
   ```

4. **Set up environment variables:**
   Create a `.env` file in the root directory and add your Google AI Studio API key. The `.env` file is listed in `.gitignore`, so the key is never uploaded to GitHub:
   ```env
   GOOGLE_API_KEY=your_google_ai_studio_api_key
   ```
5. **Run the server:**
   ```bash
   npm start
   ```
   Open `http://127.0.0.1:3000` in your browser to view the app.

---

## Project Structure
```text
AIS-Under_The_Sea/
├── README.md                      # Project overview, course info, features
├── package.json                   # Dependencies and the npm start script
├── package-lock.json
├── .gitignore                     # Excludes .env and node_modules
├── server.js                      # Node.js server, static files, and /api/chat (Gemini)
└── public/                        # Frontend served by the server
    ├── index.html                 # Deep Ocean page (landing page)
    ├── reef.html                  # Coral Reef biome page
    ├── polar.html                 # Polar Seas biome page
    ├── script.js                  # Scroll-driven dive for the Deep Ocean page
    ├── reef.js, reef.css          # Coral Reef content, quiz questions, and styles
    ├── polar.js, polar.css        # Polar Seas content, quiz questions, and styles
    ├── biomes.js, biomes.css      # Biome navigation (side arrows and menu)
    ├── cleanup-game.js            # Ocean Cleanup Challenge
    ├── sebastian.js               # Mascot chatbot and quiz interface
    ├── sebastian.css              # Mascot and chat styles
    ├── sebastian-chat.css         # Chat window styles
    ├── sebastian-additions.css    # Additional mascot and chat styles
    ├── biome-art.js               # Pixel art for the biomes
    ├── pixel-art.js               # Pixel art drawing
    ├── pixel-art-biomes.js        # Pixel art scenes for each biome
    ├── pixel-fit.js               # Pixel art sizing
    ├── pixel-motion.js            # Pixel art animation
    ├── styles.css                 # Global styles
    ├── dive-pixel.ttf             # Pixel font
    └── favicon.png                # Site icon
```

---

## Team Members
* **Aliya Jayme** – **(ROLE)** – [GitHub](https://github.com/liyajayme)
* **Andrea Keisha To Chip** – **(ROLE)** – [GitHub](https://github.com/ShadowZarina)
* **Enoch Matugas** – **(ROLE)** – [GitHub](https://github.com/Herondonor)
* **Kent Rojas** – **(ROLE)** – [GitHub](https://github.com/kentandrew-ro)
* **Vhea Canicula** – **(ROLE)** – [GitHub](https://github.com/heavyy11)

---

## Acknowledgments**(FILL IN)**
* [Google AI Studio](https://aistudio.google.com/) and Google Gemini for the AI-assisted development and the chatbot.
* [NOAA Ocean Explorer](https://oceanexplorer.noaa.gov/) and the [United Nations SDG 14 targets](https://sdgs.un.org/goals/goal14) for the ocean information and sources used on the website.
* Third-party APIs, icon libraries, or tutorials used.
