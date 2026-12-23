<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/worddealer-logo-dark.svg">
    <img src="assets/worddealer-logo.svg" alt="WordDealer" width="360">
  </picture>
</p>

<p align="center"><b>A class game wizard for English teachers.</b><br>
Pick a game, a level and a look, paste the prompt into any AI, and get a ready-to-play word game as one HTML file.</p>

---

## What it does

WordDealer is a single web page. You fill in a short form (game, level, topic, words, style) and it writes the prompt for you. The AI writes the content and an original look; WordDealer's built-in engine does the rest, so every game works.

- **14 games:** crossword, word search, hangman, Wordle-style, memory, "What am I?", odd one out, category race, anagrams, sentence scramble, phrase reveal, spot the mistake, escape room and board game.
- **Levels A1 to C2:** vocabulary, sentences and explanations match the level.
- **Class and homework in one file:** on a computer the game has big text for sharing your screen on Zoom; on a phone or a tablet it fits the student's screen, with instant feedback. It chooses by itself.
- **Keeps its place:** turning the phone or reloading the page goes back to the same point in the game.
- **Works with any AI:** Fast mode works with Claude, Gemini, DeepSeek, ChatGPT and small free models.
- **Your own material:** paste an article, a video transcript or your students' own mistakes, and the game is built from it.
- **One file per game:** double-click to play, share it by email or put it on a website. Light and dark mode in every game.
- **Fits any screen:** every game fits a laptop or a phone, and its buttons are always in view.
- Instructions in English or Spanish (Argentina).

## Quick start

1. Open `index.html` in your browser (or the GitHub Pages site).
2. Fill in the form. Leave the build mode on **Fast — any AI**.
3. Click **Copy prompt** and paste it into an AI chat (links to Claude, Gemini, DeepSeek and ChatGPT are under the button).
4. Copy the AI's whole answer and paste it into **Step 2: Build the game**.
5. Click **Build & download**. Your game is ready.

If the AI makes a mistake, WordDealer lists it and gives you a **fix request** to send back to the same chat.

## Build modes

| Mode | Best for | What you get |
|---|---|---|
| **Fast — any AI** | Any AI, including free ones | The AI sends data; WordDealer builds the game file |
| **Fabulous — strong AI** | A top AI like Claude, ChatGPT or Gemini (paid versions work best) | A one-of-a-kind game designed and coded from scratch, sent back as a file |

## Files

| File | What it is |
|---|---|
| `index.html` | The wizard. Contains the game engine. |
| `reference.html` | Full reference with a drawn step-by-step guide: every field, game, answer format and fix. The wizard's **Help** button opens it. |
| `assets/` | The logo for light and dark backgrounds (`worddealer-logo.svg`, `worddealer-logo-dark.svg`) and the square icon (`worddealer-icon.svg`). |

To publish with GitHub Pages, turn Pages on for the repository: the wizard opens at the site's address, and the reference at `/reference.html`.

## Privacy

Everything runs in your browser. The form, your saved settings and the games you build stay on your device. The only outside requests are Google Fonts and the AI chat you choose to paste into.

## Credits

WordDealer is made by **Jerónimo Visñovezky**, English teacher, with help from Claude.
