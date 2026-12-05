---
layout: post
title: "Valence for Android 1.5.24 alpha - stops replies that repeat themselves, looks back in long chats"
date: 2026-12-04
description: "Valence for Android 1.5.24 alpha: the on-device model stops a reply that keeps repeating itself, can search back through a long chat, and always knows today's date. Regenerate no longer hides your question."
---

The on-device model now stops a reply that is going round in circles, can look back through a long chat when it needs to, and always knows today's date.

## New

- **Replies that repeat themselves are stopped.** If the on-device model starts writing the same word or phrase over and over, Valence stops it after a few lines instead of letting it fill the chat. The reply ends with *[Stopped: the reply was repeating itself]*. Normal answers, lists and code are left alone.
- **Looking back in a long chat.** When a chat gets too long for the model to see all of it, the model is told that earlier messages were left out and can search the conversation for them. Ask "what was the first thing I told you?" and it looks it up instead of guessing. You will see a "Search this conversation" step above the answer.
- **Today's date on every reply.** Regenerated replies now know the date too, not just the first reply.

## Fixed

- **Regenerate no longer hides your question.** After you had regenerated one reply, regenerating a later one made the question above it disappear from the screen. The question was never lost, only hidden.

## Known issues

- **The repeat stop** watches on-device replies only, not cloud providers, Kids Mode or the model's thinking text.
- **A reopened cut-off chat** shows the offer again but not the length-limit note or the chat-nearly-full warning.
- **A reply can stop a little short of the bottom** of the chat and show the scroll-down arrow.
- **A brief dark corner** can flash when you turn some phones sideways.

## Download

**[Valence-1.5.24-alpha-arm64.apk](https://helixailabs.com/valence/Valence-1.5.24-alpha-arm64.apk)** · 64-bit Android 7.0+ · 34 MB

SHA-256: `1C5554132F2379E35C3ACEC2240ABF1B97AEF76B49BFD299D0D23B169F229EAA`

Installs straight over 1.5.14 or later and keeps your chats and your downloaded model.

Found something broken? Write to help@helixailabs.com.
