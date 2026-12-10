---
title: "Vigie"
url: https://connectedmate.com/en/apps/vigie/
lang: en
---

MCP · Node.js · Open source

# Vigie

Your coding agent checks known vulnerabilities before it installs a package, every time, across several public databases.

[Visit the site](https://connected-mate.github.io/vigie/en/) [View on GitHub](https://github.com/Connected-Mate/vigie)

## How it works

### The steps, in order

- Copy a prompt
- The agent sets it up
- It checks before it installs

A vigie is the lookout who watches the forest from the tower and calls the fire in while it is still small. Vigie does that for the packages your project is built on: your coding agent gives it names and versions, it cross-checks four public vulnerability databases — OSV.dev, CISA KEV, EPSS and CERT-FR — plus deps.dev for early signals, and gives one answer sorted by urgency: what is wrong, how urgent it is, and which version to move to. The version it recommends is itself checked before it is recommended.

Three ways in, one engine. Tools for the agent (MCP), to check exact package versions, a whole project, or technologies by keyword. A hook, because instructions can be forgotten and a hook cannot: before a command that installs or runs a package, the command is blocked when the package has a high-priority known vulnerability or is malicious, and the agent gets the report and the fix; after each install, the project is checked again. And a command line, vigie check, for you and for your CI.

Setup is one prompt pasted into Claude Code, Codex, Cursor, Gemini CLI, Copilot or Windsurf, from your project folder: the agent sets Vigie up on top of it, without changing your code, then shows you the report for your own project. No account, no API key and no dependency: plain Node.js (18 and later), small enough to read before you trust it.

It is plain about its limits. Only publicly disclosed vulnerabilities in published packages are covered: not flaws in your own code, not misconfiguration, not vulnerabilities nobody has reported yet. A clean verdict means "nothing known today", not "safe". When a database does not answer, Vigie names it and never says "all clear". What leaves your machine: package names and versions, never your code. Free, under the MIT license; tested on macOS with Node 22.

Built by Connected Mate, in Paris. Open source on GitHub.

[View on GitHub](https://github.com/Connected-Mate/vigie)

## Our other apps

macOS · Windows · Linux

### GPT Image Studio

An image studio that runs on your own computer and draws with GPT Image on your ChatGPT subscription, with no API key.

Web

### Vitrine

Drop a screenshot and get a post-ready visual at the right size for X, LinkedIn, Instagram or Product Hunt, without anything leaving your browser.

macOS

### Hex by Alex

My take on Hex, the open-source dictation app by Anomaly: hold ⌥, speak, and the text appears. An unofficial fork, free.

MCP · macOS

### iMessage Connector

Your coding agent texts you when the job is done, and you answer from your iPhone, under rules it cannot loosen.

macOS

### Builder Nutch

Several Claude Code, Codex and Kimi Code accounts on one Mac, and the right one picked in a click — or by the quota you have left.

macOS

### Balaye

Sweep your Mac one file at a time. One file, one card, its real preview — swipe left for the Trash, right to keep it.

Web · iOS

### Annotate Kit

Point at the pixel, and the agent gets the change. One idea, two products: the web and iOS.

macOS

### Better Dictate

Native voice dictation for the Mac, powered by Whisper. Private, accurate, very fast transcription — 100% offline.

iOS

### Dys Keyboard

The keyboard we should all have had. Bigger keys, and a colour code that guides the eye and spares the memory.

iOS · Apple Watch

### NoteTaker AI

Records, transcribes and analyses your conversations. 100% private.

iOS · Apple Watch

### Pock

Your net worth, at a glance. Bank accounts, investments, crypto and property in one elegant, fully private app.

MCP · macOS

### SpecDrive

Spec-driven development, enforced: specs, scenarios, proof-gated tasks and independent review.

[Our apps](https://connectedmate.com/en/apps/)

Shall we talk?

## Tell us what you have in mind.

WhatsApp to move fast, e-mail if you would rather write at length. Either way, you get us, not a form.

[Message us on WhatsApp](https://wa.me/alexandre.cormeraie?text=Hello%20Alexandre%2C%20I%20am%20coming%20from%20connectedmate.com%20and%20would%20like%20to%20talk.) [or by e-mail](mailto:alex.connectedmate@gmail.com?subject=Connected%20Mate)

answered within 24 h.
