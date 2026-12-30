# Quizzer

A Chrome extension that makes a short quiz from the article you're reading.

<!-- SCREENSHOT: side panel showing a graded question -->

## What it does

- Opens in Chrome's side panel
- Pulls the article text out of the page
- Generates five multiple-choice questions
- Checks each answer as you go, then shows your score and lets you restart

## How it works

- **Extension:** React, TypeScript, Vite and Tailwind (Manifest V3). A content script extracts the article with Mozilla Readability.
- **Server:** a small Express app that sends the text to Claude and returns the quiz. It runs locally and keeps the API key out of the extension.

## What I built

This is a solo project: the extension, the quiz interface, the server and the prompts. A quiz history screen is in progress on the `history-dashboard` branch.

## Run it

1. `npm install`
2. Create `.env` with `ANTHROPIC_API_KEY`
3. `npm run server` (port 3000)
4. `npm run build`
5. In `chrome://extensions`, turn on Developer mode, choose "Load unpacked" and select `dist`
6. Open an article, click the Quizzer icon, extract the content and generate a quiz

The server has to be running while you use the extension.
