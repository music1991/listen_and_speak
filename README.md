# Listen & Speak

Interactive web app to **practice pronunciation in Spanish and English** using the browser's
text-to-speech engine.

**Live demo:** [listen-and-speak.vercel.app](https://listen-and-speak.vercel.app)

## Features

- **Alphabet**: hear how each letter is pronounced
- **Examples**: a word for every letter, read aloud
- **Phrases**: type any text and listen to it
- Spanish and English for both the interface and the voice
- No backend and no dependencies beyond React: speech runs on the Web Speech API (`SpeechSynthesis`)

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Web Speech API.

## Project structure

```
src/
├── modules/       # Main menu, Alphabet, Example and Phrase modules
├── components/    # text-to-speech component
├── utils/speech.ts
├── context/       # language context
└── translations/  # es / en
```

## Getting started

```bash
npm install
npm run dev
```

Works in any modern browser with speech synthesis support (Chrome, Edge, Safari).
