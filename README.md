# 💃 Bollywood Beat Dancer

An interactive, browser-based dance animation that synchronizes Bollywood-inspired choreography with music. Users can paste a YouTube song link, enter a direct audio URL, or upload a local music file and watch an animated human character dance to the rhythm.

## ✨ Features

- **YouTube Integration** — Play music directly using YouTube video links.
- **Real-Time Beat Detection** — Analyze audio frequencies using the Web Audio API.
- **Dynamic Choreography** — Hip sways, shoulder movements, hand gestures and rhythmic footwork.
- **Audio URL Support** — Play music from direct MP3 and WAV links.
- **Local Audio Upload** — Upload music directly from your device.
- **Adjustable BPM** — Control dance tempo between 65 and 180 BPM.
- **Tap-to-Beat Synchronization** — Manually synchronize dance movements with music.
- **Beat Offset Control** — Fine-tune synchronization.
- **Dynamic Stage Lighting** — Animated spotlights and visual effects.
- **Silent Demo Mode** — Preview choreography without loading music.
- **Responsive Interface** — Clean, interactive browser-based experience.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| JavaScript | Animation and application logic |
| Canvas API | Human character rendering and choreography |
| Web Audio API | Audio analysis and beat detection |
| YouTube IFrame API | YouTube playback and synchronization |
| GitHub Pages | Static website deployment |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ayush83090/Bollywood-Beat-Dancer.git
```

### 2. Navigate to the project directory

```bash
cd Bollywood-Beat-Dancer
```

### 3. Start a local server

```bash
python -m http.server 8000
```

### 4. Open the application

Visit:

```text
http://localhost:8000
```

No additional dependencies or package installations are required.

## 🎵 How to Use

1. Open the application in your browser.
2. Copy a YouTube song link, such as Sheila Ki Jawani.
3. Paste the link into the song input field.
4. Click **Load Song**.
5. Start music playback.
6. Adjust BPM and beat offset for better synchronization.
7. Enjoy the dance animation!

Alternatively, upload a local audio file for automatic beat detection.

## ⚙️ How It Works

### Audio Analysis

The Web Audio API processes audio signals and extracts frequency information using an analyser node. Low-frequency energy changes are used to identify potential beats and estimate the music tempo.

### Dance Animation

The Canvas API renders an articulated human character. Mathematical functions and rhythmic animation cycles control body movements, limb positions, footwork and transitions between dance sequences.

### YouTube Synchronization

The YouTube IFrame API provides playback timing information. The animation uses the current playback position, selected BPM and beat offset to synchronize choreography with the music.

### Processing Pipeline

```text
Song URL / Audio File
          |
          v
     Music Playback
          |
          v
 Audio Analysis / Playback Clock
          |
          v
    Beat Synchronization
          |
          v
    Choreography Engine
          |
          v
 Canvas Rendering & Animation
```

## 📂 Project Structure

```text
Bollywood-Beat-Dancer/
├── index.html
└── README.md
```

## 🎮 Controls

| Control | Function |
|---|---|
| Load Song | Load music from a URL |
| Load Your Song | Upload a local audio file |
| Play / Pause | Control dance animation |
| Tap Beat | Manually synchronize rhythm |
| Tempo | Adjust dance speed |
| Beat Offset | Fine-tune synchronization |
| Restart | Restart playback and animation |

## ⚠️ Limitations

- YouTube synchronization is tempo-based rather than direct audio-frequency analysis.
- Direct audio analysis requires appropriate cross-origin permissions.
- Some YouTube videos restrict embedded playback.
- Spotify, Apple Music and SoundCloud page links are not supported.
- Choreography is original and does not reproduce official movie choreography.

## 🔮 Future Enhancements

- 3D human characters using Three.js.
- More realistic skeletal animation.
- Multiple dancers and customizable avatars.
- Advanced music tempo estimation.
- AI-powered choreography generation.
- Multiple dance styles including Hip-Hop, Bhangra and Freestyle.
- Customizable costumes and stage environments.
- Video recording and animation export.

## 🤝 Contributing

Contributions, feature suggestions and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a pull request.

## 👨‍💻 Author

**Ayush Pandey**

GitHub: [@ayush83090](https://github.com/ayush83090)

## 📌 Disclaimer

This project is developed for educational and entertainment purposes. No copyrighted songs are distributed with the application. Users are responsible for ensuring that they have permission to use their selected audio.

---

⭐ If you enjoy this project, consider giving the repository a star!
