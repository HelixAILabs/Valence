---
layout: post
title: "Valence for Android 1.5.25 alpha - look-back works with web search off"
date: 2026-12-05
description: "Valence for Android 1.5.25 alpha: the on-device model can search back through a long chat even when web search is switched off."
---

Looking back in a long chat now works when web search is switched off.

## Fixed

- **Look-back with web search off.** If you had declined web search, a long chat never offered the model the "Search this conversation" step, so a question like "what is my dog's name?" got "I don't know" even though you had told it earlier. The model is now offered the step whenever earlier messages no longer fit, with or without web search.

## Known issues

- **The model does not always look back.** It is offered "Search this conversation" in a long chat, but it sometimes answers from what it remembers about you, or guesses, instead of searching. Ask again, or ask it to search the chat. A fix is being worked on.
- **The repeat stop** watches on-device replies only, not cloud providers, Kids Mode or the model's thinking text.
- **A reopened cut-off chat** shows the offer again but not the length-limit note or the chat-nearly-full warning.
- **A reply can stop a little short of the bottom** of the chat and show the scroll-down arrow.
- **A brief dark corner** can flash when you turn some phones sideways.

## Download

**[Valence-1.5.25-alpha-arm64.apk](https://helixailabs.com/valence/Valence-1.5.25-alpha-arm64.apk)** · 64-bit Android 7.0+ · 34 MB

SHA-256: `F052915047F78E6F7C9BA23102BF2F13E4C64D1968EDC58453AFB3B6E6F0CFE0`

Installs straight over 1.5.14 or later and keeps your chats and your downloaded model.

Found something broken? Write to help@helixailabs.com.
