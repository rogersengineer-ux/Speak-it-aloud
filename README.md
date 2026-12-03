# Speak It

Paste any text and hear it read aloud in natural **US**, **UK** or **Australian** voices. Works on PC, Mac, iPhone and Android. No build step, no API keys, no server. Nothing you paste ever leaves your device.

## Features

**Listening**
- Three accents with one tap: American, British, Australian
- Automatically ranks your device's voices and **hides the robotic ones** (old Windows voices, eSpeak, Apple novelty voices). A toggle shows them if you really want them.
- Reads sentence by sentence for smooth playback of long text
- Play, pause, previous/next sentence, stop, speed and pitch

**Reading along**
- **Highlighting:** the current sentence is lit, and each word lights up as it's spoken (word-level works with Edge Natural and Apple voices; Google online voices highlight by sentence)
- **Auto-scroll:** keeps the spoken line in view. Scroll away and it waits 5 seconds, with a "Back to reading" button to jump straight back.
- **Reading style:** 4 fonts (Clean, Book, Hyperlegible, Lexend), text size 14 to 48px, line spacing, 5 page colours (Midnight, Slate, Paper, Sepia, High contrast) and 5 highlight colours
- **Focus mode:** hides everything except the text, full screen, with a floating control bar (play, sentence skip, text size, speed) that fades away while reading and returns when you move the mouse or tap
- Tap any sentence to jump there

**App comforts**
- Remembers your text, accent, voice and reading style
- Installable as an app on your phone or desktop (PWA) and works offline
- Keeps the screen awake while reading on supported phones; haptic taps on Android
- Shortcuts: `Ctrl/Cmd + Enter` play or pause, `F` focus mode. In focus mode: `Space` play or pause, `←` `→` sentences, `+` `-` text size, `Esc` exit

## Deploy to GitHub Pages

1. Create a new repository on GitHub, for example `speak-it`.
2. Upload every file in this folder to the root of the repo (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `README.md`).
3. Go to **Settings › Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
4. After a minute the app is live at `https://<your-username>.github.io/speak-it/`.

To install it like an app: on iPhone, open the link in Safari › Share › **Add to Home Screen**. On Android or desktop Chrome/Edge, use the install icon in the address bar or the menu's **Install app**.

## Getting the most natural voices

Speak It uses the speech voices built into your browser and operating system, so voice quality depends on where you open it.

| Device | Best option |
| --- | --- |
| **Windows PC** | Open in **Microsoft Edge**. It includes free neural voices for all three accents: US (Aria, Jenny, Guy, Andrew, Emma), UK (Sonia, Ryan, Libby), AU (Natasha, William). Chrome has Google US and UK voices but no Australian. |
| **Mac** | Use Edge for the neural voices, or in Safari download Premium voices: System Settings › Accessibility › Spoken Content › System Voice › Manage Voices. |
| **iPhone / iPad** | Settings › Accessibility › Spoken Content › Voices › English. Download **Enhanced** or **Premium** voices for United States, United Kingdom and Australia (for example Ava, Zoe, Evan / Serena, Jamie, Stephanie / Karen, Lee, Matilda). Reload the page afterwards. |
| **Android** | Settings › System › Languages › Text-to-speech output › Speech Services by Google › Install voice data › English, then install the Australia, UK and US voices. |

Each voice in the list is tagged **Natural**, **Premium**, **Enhanced** or **Good** so you can see what you're getting. If an accent has no good voice on your device, the app tells you exactly how to add one.

## Notes

- Edge's Natural voices stream from Microsoft, so they need an internet connection. Apple Premium/Enhanced and Android voices work offline once downloaded.
- On phones, speech usually stops if you lock the screen or switch apps. That's a browser limitation.
- When you update `index.html`, bump `VERSION` in `sw.js` so installed copies refresh.

## Files

```
index.html            the whole app (HTML, CSS, JS)
manifest.webmanifest  install-as-app settings
sw.js                 offline cache
icon.svg / icon-*.png app icons
```

MIT licensed. Do what you like with it.
