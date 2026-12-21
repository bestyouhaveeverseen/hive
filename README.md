# Hive

A Mac app that sends each of your messages to the AI best suited for it: Claude, ChatGPT (Codex),
Gemini (Antigravity) or GitHub Copilot. It uses each company's own official command-line app,
signed in with **your own** account, so it works with whichever of the four you already pay for
(or the free ones). One is enough; more gives Hive more to choose from.

## What you need

- A Mac with macOS 15 (Sequoia) or later, Apple silicon or Intel.
- An account with at least one of:
  - **Claude**: a paid plan (Pro, Max, Team or Enterprise).
  - **ChatGPT**: any plan (Free gets limited use). Codex comes with the ChatGPT Mac app.
  - **Gemini**: a Google account (free, with a weekly limit).
  - **GitHub Copilot**: a GitHub account (Copilot Free works).

## Install

1. Download **Hive-x.y.z.zip** from the [latest release](https://github.com/bestyouhaveeverseen/hive/releases/latest).
2. Double-click the zip, then drag **Hive** into your **Applications** folder.
3. Open Hive. Because it isn't from the App Store, macOS may say it can't verify the app:
   click **Done**, open **System Settings → Privacy & Security**, scroll down and click
   **Open Anyway** next to the message about Hive, then confirm.
4. Hive opens on **Connect your AIs**. For each AI you have:
   - **Install…** runs that company's official installer (into your home folder; no Mac
     password needed). For ChatGPT, it sends you to the ChatGPT app download instead.
   - **Sign In** opens your browser to sign in with your own account.

That's it: type a message and press Return.

## What it does

- **Picks the AI, model and effort** for each message, or use the menus under the message box to
  choose yourself. If one AI is at its limit or fails, Hive moves to the next one.
- **Shows your usage**: each AI's current limit in the sidebar (hover for the weekly limit too).
- **Projects**: point a chat at a folder so the AI can read your files. It can't change anything
  until you turn on **Allow edits** for that chat.
- **Council mode** (off unless you pick it): every AI answers, they rank each other's answers
  without seeing names, and one combines the best into the reply.
- **Switch AIs mid-chat**: the new AI gets the conversation so far.
- **Pictures in**: drop screenshots or photos on the chat, or paste them with ⌘V. Every AI sees them.
- **Files and pictures out**: ask for a PowerPoint or a Word document and Hive builds the file from
  the AI's answer. Ask for a picture and ChatGPT (Codex) draws it, if you have ChatGPT. Both show up in the chat.
- **Fact-check mode**: one AI answers and an AI from another company checks it, marking only the
  lines it disagrees with. Hover a marked line to see why.
- **Quizzes**: paste a list of practice questions and Hive asks them one at a time, word for word,
  marks your answers and shows your score.
- **Files tab**: for a chat in a folder, see its files live, with the ones the AI changed marked.
- **Blind duels** (off unless you turn them on in Settings): now and then two AIs answer without
  names, you pick the better one, and Hive learns which AI you prefer.
- **Wait for a limit**: when an AI is near its limit, Hive can send your message for you once the
  limit resets. While it works, it keeps your Mac awake and lets you know when it needs you.

## Your accounts and safety

- Hive only runs the official apps. It never sees your passwords or sign-in tokens, and needs no
  API keys.
- No AI can delete files or run risky commands. Claude, Gemini and Copilot get no shell at all;
  Codex can only run read-only commands inside its own sandbox. Each AI can edit files in a
  project folder only after you turn on **Allow edits**.
- Hive keeps your chats on your Mac. Each message goes only to the AI company answering it, the
  same as using that company's own app.

## Updates

Hive checks this page for a newer version (at most every 6 hours) and tells you when one is
out. Download it the same way and replace the old copy in Applications.

## Remove

Drag Hive from Applications to the Trash. Its chats and settings are in
`~/Library/Application Support/Hive`. The AI apps it installed stay; each has its own uninstall.
