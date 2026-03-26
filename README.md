🎧 DarkBeats Desktop
DarkBeats is a feature-rich, neumorphic web music application built for an immersive listening experience. It bypasses standard iframe limitations by utilizing a custom dual-engine architecture (YouTube Data API + Piped API) to deliver raw audio streams with full MediaSession and background playback support.

✨ Key Features:

Smart Audio Engine: Automatically falls back between Piped raw audio and YouTube iframes to ensure uninterrupted playback.

Interactive 3D Device Detection: Uses Gemini AI to classify connected Bluetooth audio devices (TWS, neckbands, speakers) and triggers an Apple-style glassmorphism popup with rotating Three.js models.

Spotify-Style Smart Radio: Automatically generates infinite, deduplicated playback queues mixing same-artist and similar-genre tracks based on your listening history.

Real-Time Lyrics: Fetches and synchronizes LRC lyrics directly to the music using the LRCLIB API.

Cloud Sync: Firebase Authentication and Firestore integration to save your favorite tracks and playlists across devices.

Dark Neumorphism: A gorgeous, responsive UI featuring soft shadows, custom progress scrubbers with haptic feedback, and a dedicated 3-panel desktop layout.
