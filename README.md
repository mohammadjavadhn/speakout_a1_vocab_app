# Speakout 3rd Edition A1 — Interactive Vocabulary Companion

An offline-compatible, mobile-first HTML5 vocabulary study and practice web application for **Speakout 3rd Edition (A1)**, designed for phones, tablets, and classroom browsers.

**Live App:** `https://mohammadjavadhn.github.io/speakout-a1-vocabulary/`

---

## Features

### 📖 Learn Mode
- **Unit & Lesson Navigation:** Browse all **592 vocabulary items** across **Lead-in** and **Units 1–8** (46 topics), with quick filter chips for **Main Lesson** (345), **Vocabulary Bank (`VB`)** (216), and **How to… (`HT`)** (31).
- **Audio-First Pronunciation:** Instant **UK / US** accent switcher, normal playback (`🔊`), **0.75× slow mode** (`🐢`), and click-to-listen example sentences powered by the Web Speech API.
- **Tap-to-Reveal Persian Meanings (`فا`):** Defaults to English-first cards with tap-to-reveal Persian translations, plus a header toggle to keep Persian always visible for beginners.
- **Visual Cues & Smart Cards:** Custom card layouts featuring country flags (`1A VB`), live hex colour swatches (`3A VB`), number badges (`Lead-in`, `2A`), alphabet tiles (`1C`), and topic emojis.
- **Local Progress Tracking:** Bookmark `⭐ Tricky` words and mark words `✓ Mastered` with zero login required (`localStorage`).

### ⚡ Practice Arena
- **🃏 Flashcards:** 3D tap-to-flip cards with audio on front and back; cycle *Still Learning* cards back into the deck or mark *Know It*.
- **🎧 Listen & Tap:** Auto-playing audio recognition drills with replay and slow playback controls.
- **📝 Gap-Fill:** Context cloze practice using real coursebook example sentences with optional Persian hints.
- **🔗 Pair Match:** Adaptive 5-pair matching boards featuring **Countries ↔ Nationalities**, **Verb + Phrase Builder**, **Opposites**, and **English ↔ Persian**.

### 🏆 Unit Check Quiz
- **10- or 15-Question Assessments:** Combines Meaning Match, Listen & Choose, and Sentence Gap-Fill questions with streak tracking and saved personal best scores per unit.
- **Review & Telegram Score Sharing:** Lists missed words for 1-tap saving to `⭐ Tricky` and generates a formatted completion receipt ready to send on Telegram.

---

## Dataset Summary

| Unit | Total | Main | VB | How to… | Topics |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Lead-in** | 54 | 32 | 22 | 0 | 5 |
| **Unit 1** | 110 | 54 | 50 | 6 | 6 |
| **Unit 2** | 64 | 38 | 26 | 0 | 5 |
| **Unit 3** | 67 | 42 | 19 | 6 | 6 |
| **Unit 4** | 68 | 37 | 24 | 7 | 5 |
| **Unit 5** | 48 | 40 | 8 | 0 | 4 |
| **Unit 6** | 64 | 30 | 29 | 5 | 5 |
| **Unit 7** | 64 | 46 | 11 | 7 | 5 |
| **Unit 8** | 53 | 26 | 27 | 0 | 5 |
| **TOTAL** | **592** | **345** | **216** | **31** | **46** |

---

## Repository Structure

```text
├── index.html                        # Single-file HTML5/CSS3/JS web application (592 entries embedded)
├── SO3_A1_Wordlist_Enriched.xlsx     # Cleaned & enriched dataset with Persian translations & changelog
└── README.md                         # Project documentation
```

---

## Deployment

This app requires **no build tools, frameworks, or external assets**:

1. Upload `index.html` to the root of a GitHub repository.
2. Go to **Settings → Pages**, select the `main` branch (`/ (root)`), and click **Save**.
3. Open the published GitHub Pages URL on any smartphone, tablet, or desktop browser.

---

Made with ♥️ by **Teacher Hassani-Nejad** • [@MohammadJavadH](https://t.me/MohammadJavadH)
