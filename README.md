# Study tools

Two independent projects live in this repository: the **study agent** for macOS and **QUIZ.ME**, a small offline quiz app.

## Study agent (macOS) — `studying-agent/`

This repository also contains **studying-agent**: a small background agent for macOS that turns a folder into a study helper.

**What it does**

1. You drop a file with exam or homework questions (a screenshot, PDF, text file) into a folder you chose, for example an iCloud Drive folder you can reach from your iPhone.
2. The agent notices the new file and gives it to Claude (Claude Code CLI, logged in as you) together with a *tutor guide*, a markdown file describing your course (formulas, exam format, how to answer).
3. Claude answers with the **solution procedure** (for example the exact Gretl menu steps for econometrics, or the formula chain for business valuation), one short step per line.
4. Each line is delivered as a separate message: a macOS banner on your computer, a phone push (ntfy), iMessage, Telegram or Pushover, as you choose.
5. The processed file is moved to your Downloads folder.

```
  file dropped into folder
            │
   launchd (watches the folder + polls every 60 s)
            │
   process.sh ── copy to private staging dir ──► claude -p (Read tool only, guide loaded once per launch)
            │
   answer text ──► split into lines (max 200 characters) ──► your chosen delivery methods
            │
   file moved to ~/Downloads
```

[![Download Study Agent](https://img.shields.io/badge/Download-Study%20Agent-2ea44f?style=for-the-badge)](https://github.com/fymmmb76w2-alt/QUIZ.ME/releases/latest/download/Study-Agent.zip)

**One click, no terminal:** press the button, open the downloaded `Study Agent` folder in Downloads, double-click **Study Agent.app** (first time: right-click, Open). The window walks through the setup, has a Back button on every page, and stays your control panel (on/off, change settings, update, uninstall). The terminal instructions below are the alternative.

**Requirements:** a Mac and a Claude account. The terminal command below installs git and Claude Code if they are missing; **Study Agent.app** needs Claude Code already installed and signed in. iMessage delivery also needs Messages signed in.

**Install**

```bash
curl -fsSL https://raw.githubusercontent.com/fymmmb76w2-alt/QUIZ.ME/claude/funny-pasteur-p7faj7/studying-agent/bootstrap.sh -o /tmp/study-agent.sh && bash /tmp/study-agent.sh
```

The command installs whatever is missing and waits for each step before the next one:

1. **git:** if it is missing, Apple's installer window opens. Click Install; the script waits until it is done.
2. **Claude Code:** if it is missing or signed out, a second Terminal window opens, installs it and starts the sign-in in your browser. The first window waits, then continues.
3. **Study agent:** it is downloaded to `~/quiz.me` (another folder: put `STUDY_AGENT_DIR="/full/path"` before `bash`) and the setup menu opens.

If something is interrupted, run the same command again; finished steps are skipped. macOS may warn that a pasted command could be malware. The warning is generic for commands that download and run a script, and it is a good habit to check: read [`bootstrap.sh`](studying-agent/bootstrap.sh) first, or use the download button instead.

`./setup.sh` is an interactive, mouse-clickable menu: it asks how answers should be delivered, lets you pick the folder in a Finder window, lets you pick a tutor guide (`studying-agent/guides/`), and then installs the background agent. Then:

1. Allow Automation for Messages when macOS asks (iMessage delivery), or allow notifications for Script Editor (macOS banner).
2. Give `/bin/bash` **Full Disk Access** (System Settings → Privacy & Security → Full Disk Access), otherwise macOS blocks background reads of iCloud, Desktop or Documents folders.
3. Drop a test file with a question into the folder and wait about a minute.

**Turn on / off, update (optionally automatic), change settings, remove**

```bash
~/.studying-agent/control.sh autoupdate ~/.studying-agent on   # automatic updates from GitHub releases (on by default)
~/.studying-agent/control.sh off            # stop the agent (also after reboot); `on` starts it, `status` shows it
./studying-agent/setup.sh --control         # control panel: on/off, change settings, update now (opens by itself after the setup)
git pull && ./setup.sh                      # change settings (current values are the defaults)
./update.sh ~/.studying-agent               # pull and reinstall with the stored settings
~/.studying-agent/uninstall.sh              # remove the agent (logs are kept)
```

Full documentation (every setting, delivery options, troubleshooting): [`studying-agent/README.md`](studying-agent/README.md).

**Security notes**

- The agent starts Claude with only the `Read` tool, limited to a private staging copy of one file at a time. Claude cannot run commands, edit files, use the network or read the rest of your disk while processing a file (see the audit notes in `studying-agent/SECURITY.md`).
- Files in the watched folder are treated as untrusted data. Only put files there that you or people you trust created, especially in shared iCloud folders.
- Tokens (Telegram, Pushover) and the ntfy topic are stored in `~/.studying-agent/config.env` with owner-only permissions. The public ntfy server sees the answers, so use a random topic or a self-hosted server.
- Tutor guides are loaded as trusted instructions: only install guides from sources you trust, and review changes after `git pull`.

---

# QUIZ.ME (browser quiz app)

A minimal, no-framework quiz app that runs entirely in the browser. Upload an XML file with your questions and start quizzing — no server, no build step, no dependencies.

## Features

- **Multiple-choice mode** — questions with 2+ answers are presented as selectable options. Incorrect questions are re-queued until answered correctly.
- **Flashcard mode** — questions with exactly 1 answer show a text input. Type your answer, submit, and compare it side-by-side with the correct one.
- **Timer** — tracks elapsed time throughout the session.
- **First-attempt success rate** — see how many questions you got right on the first try.
- **Repeat** — replay the same quiz or upload a new XML file at the end.
- **Keyboard support** — press Enter to submit/advance.
- **Dark mode** — automatically follows your system preference.
- **Fully offline** — no network requests, everything runs client-side.

## Getting Started

1. Open `index.html` in any modern browser.
2. Click **Upload XML** and select your quiz file (or download the included sample).
3. Answer questions and review your results at the end.

No install, no build, no server required.

## XML Format

```xml
<?xml version="1.0" encoding="UTF-8"?>
<quiz>
  <!-- Multiple-choice: 2-6 answers, at least one correct -->
  <question text="Which of the following are programming languages?">
    <answer correct="true">Python</answer>
    <answer correct="true">JavaScript</answer>
    <answer correct="false">HTML</answer>
    <answer correct="false">HTTP</answer>
  </question>

  <!-- Flashcard: exactly 1 answer — type and compare -->
  <question text="What is the capital of Japan?">
    <answer correct="true">Tokyo</answer>
  </question>
</quiz>
```

### Rules

| Answers | Mode | Behaviour |
|---------|------|-----------|
| 2+ | Multiple-choice | Select one or more options, then check. Wrong answers re-queue the question. |
| 1 | Flashcard | Type your answer, submit, and compare it to the correct one. Always moves forward. |

### Tips

- Multiple answers can be marked `correct="true"` for multi-select questions.
- The question text can be provided as a `text` attribute or as a `<text>` child element.
- Feed the `sample.xml` plus your own questions to an LLM and ask it to produce a valid file in the same structure.

## File Structure

```
├── index.html    — page markup
├── styles.css    — all styling (light/dark, responsive)
├── app.js        — quiz logic (parsing, rendering, scoring)
├── sample.xml    — example quiz file with both modes
└── README.md
```

## License

Do whatever you want with it.
