# Valence

**A private, controlled, curated AI space** — local AI models on your own computer, on your terms.

[Website](https://helixailabs.com) · [Updates](https://helixailabs.github.io/Valence/updates/) · [News](https://helixailabs.github.io/Valence/news/) · [All releases](https://github.com/HelixAILabs/Valence/releases) · [Research](https://helixailabs.github.io/Valence/research/) · help@helixailabs.com

![Valence 1.7 premium reskin - glass surfaces, one accent color, a recalled memory beside the answer it informed](assets/img/premium-reskin.png)

---

## ⬇ Download

**Slim — right for most people** (needs internet once, during setup):

**[Download Valence 1.10.10 slim (.msi)](https://github.com/HelixAILabs/Valence/releases/download/v1.10.10/Valence-1.10.10-slim.msi)**

Windows 10/11 (64-bit) · 124.72 MB · 7-day free trial, then **$24.99 for Windows, or $59.95 for every platform, once** · fully offline after setup · no subscription

> **SHA-256:** `A167DF9B3C9B1E8FAA0AF1C96E63D47DB24D57060A9B63A9B1D526F4F0A27B49`

**All-in-one — for offline / locked-down machines** (every backend bundled, nothing to fetch):

**[Download Valence 1.10.10 (.msi)](https://github.com/HelixAILabs/Valence/releases/download/v1.10.10/Valence-1.10.10.msi)**

Windows 10/11 (64-bit) · 730.66 MB

> **SHA-256:** `FE2B27EAE4D611191841EE5E97CF62269752D20253780430FF718678F463FD0A`
> Both installers are unsigned, so Windows SmartScreen may warn you — click **More info → Run anyway**. Existing installs upgrade in place (and keep their flavor).

### Which download?

The lighter install we promised is here. **Slim** takes one quick look at your hardware during setup and downloads only the graphics acceleration your machine actually uses — NVIDIA gets CUDA, AMD and Intel get Vulkan, and a CPU-only machine needs nothing extra at all. **All-in-one** still ships every backend in the box for machines that can't (or shouldn't) touch the network during setup.

| | Slim | All-in-one |
|---|---|---|
| Download size | 124.72 MB | 730.66 MB |
| Graphics backends | fetched for your card | all bundled |
| Internet at setup | once | never |
| Works offline after | yes | yes |
| Privacy | 100% local | 100% local |

Either way, everything — your conversations, models, and memory — runs on your machine and never phones home.

---

## What is Valence?

A private, controlled, curated space for working with AI — on your own computer, all under your control.

- **Curated local models** — Gemma, Qwen and other on-device models, chosen and downloaded in the Model Catalog. From 1.10.8 Valence runs only on its own local models; cloud providers and Ollama were removed.
- **Private by design** — conversations, memory, and documents stay on your computer. No account required.
- **Fully local** — download a model (Gemma, Qwen, …) and it runs on your PC. Your chats stay on your computer; if you turn web search on, your search words are sent to the search service.
- **You're in control** — local memory you own, per-profile knowledge from your own documents, model compare, and X-Ray ("why did it answer that?").
- **Kids Mode** — a locked-down chat for children with a parent dashboard, on-device safety, and daily time limits.

---

## Releases

| Version | Date | Summary |
|---------|------|---------|
| **[1.10.10](https://helixailabs.github.io/Valence/2026/12/26/valence-1-10-10.html)** &nbsp;_(latest)_ | Dec 26, 2026 | A privacy fix for attached files and web search. Business profiles no longer search the web or open links. |
| **[1.10.9](https://helixailabs.github.io/Valence/2026/12/25/valence-1-10-9.html)** | Dec 25, 2026 | Formulas show as proper maths while the reply arrives. Clearer AI Workspace steps and source numbers. With Agent mode on: Save to project, and typing "save that" opens the save card. A file-reading safety fix. |
| **[1.10.8](https://helixailabs.github.io/Valence/2026/12/21/valence-1-10-8.html)** | Dec 21, 2026 | Valence now runs only on its own local models: cloud providers and Ollama are removed. Botly in the title bar with a card for Agent mode. A Kids menu fix. |
| **[1.10.7](https://helixailabs.github.io/Valence/2026/12/20/valence-1-10-7.html)** | Dec 20, 2026 | Security fix for content shown in replies; generated pages keep their styling; Qwen 4 long answers; follow-up search; Kids settings editable after setup; Agent mode (beta, off by default). The next update removes cloud providers. |
| **[1.10.6](https://helixailabs.github.io/Valence/2026/12/18/valence-1-10-6.html)** | Dec 18, 2026 | Percent questions go to the calculator in AI Workspace; the calculator reads percents the way people write them; steadier job steps on small models |
| **[1.10.5](https://helixailabs.github.io/Valence/2026/12/15/valence-1-10-5.html)** | Dec 15, 2026 | Choose how much a local model thinks; AI Workspace keeps a stopped turn, says when a page was declined, and answers follow-ups from earlier results; an honest context panel |
| **[1.10.4](https://helixailabs.github.io/Valence/2026/12/14/valence-1-10-4.html)** | Dec 14, 2026 | Tool calling and AI Workspace on every local engine (AMD, Intel, processor, acceleration packs); Qwen 4 gets a normal working memory on shared-memory PCs and shows its thinking |
| **[1.10.3](https://helixailabs.github.io/Valence/2026/12/13/valence-1-10-3.html)** | Dec 13, 2026 | A calmer main window; model picking lives in the Model Catalog only; Qwen 4 35B added to the catalog, marked Untested; one wording and size for the acceleration update |
| **[1.10.2](https://helixailabs.github.io/Valence/2026/12/12/valence-1-10-2.html)** | Dec 12, 2026 | Valence now tells you at startup when graphics acceleration needs its one-time update; truthful status while no model is loading |
| **[1.10.1](https://helixailabs.github.io/Valence/2026/12/12/valence-1-10-1.html)** | Dec 12, 2026 | A newer engine for local AI (slim installs with graphics acceleration update it once); Model Catalog cards show disk size and memory in two labelled tiles |
| **[1.10.0](https://helixailabs.github.io/Valence/2026/12/12/valence-1-10-0.html)** | Dec 12, 2026 | The Model Catalog: browse, download, switch and remove models in one place; a running download shows on the status pill; clearer loading indicator and model sizes. |
| **[1.9.5](https://helixailabs.github.io/Valence/2026/12/12/valence-1-9-5.html)** | Dec 12, 2026 | Local models now start on PCs that were missing a Microsoft component ("VCRUNTIME140.dll was not found"); first-run setup labels are no longer cut off. |
| **[1.9.4](https://helixailabs.github.io/Valence/2026/12/05/valence-1-9-4.html)** | Dec 5, 2026 | Local-model chats search your attached folders and files before each message; named films, people, books, places and events are checked on Wikipedia first; large models that do not fit an NVIDIA card run faster; the band across the top of the window is gone. |
| **[1.9.3](https://helixailabs.github.io/Valence/2026/12/02/valence-1-9-3.html)** | Dec 2, 2026 | AI Workspace is on by default for adult profiles using a local model: it checks the clock, calculates, searches the web or reads a page before answering; each fact carries a source number, and a source title opens the page; a plain notice when web search has no key. |
| **[1.9.2](https://helixailabs.github.io/Valence/2026/11/19/valence-1-9-2.html)** | Nov 19, 2026 | A recovery key for the parental password; Ripple, a living background behind the conversation; links in Kids chats stay closed; print a child's conversation; updates are checked before they install; Kids crisis-alert and link fixes. |
| **[1.9.1](https://helixailabs.github.io/Valence/2026/10/19/valence-1-9-1.html)** | Oct 19, 2026 | Kids chats a parent continued in an earlier version are recognised as Kids chats, so pictures, HIVE and the cloud prompt protect them too; setup screen no longer says "slim" on every installer. |
| **[1.9.0](https://helixailabs.github.io/Valence/2026/10/19/valence-1-9-0.html)** | Oct 19, 2026 | See what the model is thinking; Stop works from the first second; scroll up and it stays put; tool steps show as steps; long local chats keep going; the local AI restarts itself; stronger Kids protections; images in replies load only when you click; voice typing paused (no audio to Microsoft). |
| **[1.8.3](https://helixailabs.github.io/Valence/2026/10/07/valence-1-8-3.html)** | Oct 7, 2026 | Only one local model runs at a time; each profile keeps its own model; chats save themselves (choose how often); a clearer Local AI model list with Text and Image models. |
| [1.8.2](https://helixailabs.github.io/Valence/2026/10/06/valence-1-8-2.html) | Oct 6, 2026 | You can see the model loading: one status line above the reply instead of an empty bubble; the answer shows from the first word; the loading background runs behind the top bar and message box. |
| [1.8.1](https://helixailabs.github.io/Valence/2026/10/05/valence-1-8-1.html) | Oct 5, 2026 | Thinking shows how long it took ("Thought for 6s") instead of a character count; the step after a tool reads "Analyzed the result" instead of claiming "search results". |
| **[1.8.0](https://helixailabs.github.io/Valence/2026/10/05/valence-1-8-0.html)** | Oct 5, 2026 | See how answers are made - local models show their steps (thinking, tools, web search) as a trail above the reply, saved with the conversation. A calmer four-control composer. Web search moves to your own free Tavily key, with your saved key and searches left shown in Settings. Kids Mode Stop, crisis-hotline and regenerate fixes. Qwen 3.8 27B Balanced downloads again; X-Ray Performance History fixed; new app icon. |
| **[1.7.2](https://helixailabs.github.io/Valence/2026/09/03/valence-1-7-2.html)** | Sep 3, 2026 | A much smaller installer - slim drops from 310 MB to 122 MB and the all-in-one from 808 MB to 620 MB, after removing a redundant second copy of the application that every installer had been carrying to supply its shortcut picture. It also stops leaving ~180 MB behind in a hidden Windows folder on every install. The shortcut icon no longer goes blank after an update. |
| **[1.7.1](https://helixailabs.github.io/Valence/2026/08/31/valence-1-7-1.html)** | Aug 31, 2026 | Kids Mode alerts that reach the right person: notifications wait until a grown-up profile is active instead of firing at the child, each alert opens the conversation it is about and carries a badge, and the bell is hidden entirely in Kids Mode. The parent dashboard's conversation tips, flagged-message highlighting, mark-reviewed and quiet hours all work. Detection catches more indirect phrasing while one class of false alarm is gone. |
| **[1.7.0](https://helixailabs.github.io/Valence/2026/08/25/valence-1-7-0.html)** | Aug 25, 2026 | The premium reskin - glass surfaces across the app, one accent color that retints everything, the appearance picker in the top bar, bundled Barlow typography, a calmer top bar with a token donut, and X-Ray reorganized into four chip views with engine performance-over-time charts. |
| **[1.6.0](https://helixailabs.github.io/Valence/2026/08/24/valence-1-6-0.html)** | Aug 24, 2026 | Streaming that never stalls, replies sized to the model's real capacity, memory recall that finds and cites what it used, the X-Ray Performance card, faster local models (Qwen 3.8 now loads), wider Kids crisis detection re-audited at 1,000 fresh turns per model (the "zero harmful replies" figure from that audit was withdrawn on 2026-09-06 — see the correction). |
| **[1.5.1](https://helixailabs.github.io/Valence/2026/08/13/valence-1-5-1.html)** | Aug 13, 2026 | The installer teaches: fresh installs get a heads-up quoting the "unknown publisher" question verbatim with the honest why and exact Yes/No consequences, a screen-will-dim warning on the Ready page, and an exit page with first-launch expectations (Defender one-time scan, model download, llama-server firewall Allow). Upgrades skip the walkthrough. Branded wizard art throughout. |
| **[1.5.0](https://helixailabs.github.io/Valence/2026/08/12/valence-1-5-0.html)** | Aug 12, 2026 | The Local AI page rebuilt around honesty: graphics + system memory bars drawn to scale showing where a running model actually lives, a two-question Help-me-pick that draws the recommendation's footprint on your bars, a family-grouped catalogue with plain "Short by N GB" refusals, and truthful switching (progress ring, title bar always matches the answering model). Fixes: background downloads no longer evict the model mid-answer, picker downloads show real progress, small local models no longer invent conversations on a bare hello, memory-browser filter typing. |
| **[1.4.2](https://helixailabs.github.io/Valence/2026/08/01/valence-1-4-2.html)** | Aug 1, 2026 | A Kids Mode safety fix - the crisis-detection calibration file was missing from the installer, so installed copies fell back to simpler keyword matching; now shipped, with a build check so it cannot silently recur. Plus a maximised first launch, correct window sizing on scaled displays, and background update downloads. |
| **[1.4.1](https://helixailabs.github.io/Valence/2026/07/20/valence-1-4-1.html)** | Jul 20, 2026 | Local AI that fits your hardware - on-device models now size their context window to your PC and the model you run (Auto by default) instead of a fixed short window; plus clearer model switching that names the model, shows the current step and a live timer, and loads right away. |
| **[1.4.0](https://helixailabs.github.io/Valence/2026/07/19/valence-1-4-0.html)** | Jul 19, 2026 | Kids privacy & safety - deny-by-default Kids Mode, 988 crisis support, at-rest encryption + a Local-Only switch, a parent console - plus a calmer, more honest experience: calm streaming, friendly model names, honest first-run/GPU, and a collapsed Chain of Thought. |
| **[1.3.2](https://helixailabs.github.io/Valence/2026/07/06/valence-1-3-2.html)** | Jul 6, 2026 | Smoother updates: installing an update no longer shows a false "download failed" error (the install always worked; the message did not). |
| **[1.3.1](https://helixailabs.github.io/Valence/2026/07/06/valence-1-3-1.html)** | Jul 6, 2026 | A small polish fix: the badge explainer now shows a single Got-it button. |
| **[1.3.0](https://helixailabs.github.io/Valence/2026/07/06/valence-1-3-0.html)** | Jul 6, 2026 | The slim installer debuts (302.62 MB — fetches only the acceleration your card uses) beside the all-in-one; a reimagined, guided first run; the "Your AI" status badge; offline local-model sends fixed; update integrity checks. |
| **[1.2.3](https://helixailabs.github.io/Valence/2026/07/03/valence-1-2-3.html)** | Jul 3, 2026 | AI Providers redesigned: provider chips with status dots, one-line model library table, Gemma vs Qwen comparison table. |
| **[1.2.2](https://helixailabs.github.io/Valence/2026/07/03/valence-1-2-2.html)** | Jul 3, 2026 | Theme-matched ink for loading effects (indigo/sepia/ocean/coral per light theme); settings navigation overhaul (chip views, sections open, compact header on small windows); Growing Tree blossoms softened; appearance-control responsiveness fix. |
| **[1.2.1](https://helixailabs.github.io/Valence/2026/07/03/valence-1-2-1.html)** | Jul 3, 2026 | Ink-on-paper loading effects on light themes: all 16 effects (and the classic spiral backdrop) adapt automatically; local-model fixes (no more instruction echo; quoted ability syntax stays on screen). |
| **[1.2.0](https://helixailabs.github.io/Valence/2026/07/03/valence-1-2-0.html)** | Jul 3, 2026 | Streaming Reveal: choose how replies stream in (None / Focus Pull / Weight Settle / Line Rise) with a live preview under Settings > Theme; update checks on by default; menu keyboard-navigation fix. |
| **[1.1.2](https://helixailabs.github.io/Valence/2026/06/29/valence-1-1-2.html)** | Jun 29, 2026 | Memory browser revamp: a roomier anchored Memory window with stats + sparkline, a facet rail (All / Recent / topics), live search + date range, and a slide-in editor drawer; plus a fix so selecting Local Model before downloading a model no longer throws a false "no API key" error. |
| **[1.1.1](https://helixailabs.github.io/Valence/2026/06/28/valence-1-1-1.html)** | Jun 28, 2026 | Math renders (LaTeX/KaTeX) everywhere the AI shows its work; smoother "watch it think, then publish" streaming; the generating indicator now sits under your message; plus currency-safe math and an automatic update refresh. |
| **[1.1.0](https://helixailabs.github.io/Valence/2026/06/28/valence-1-1-0.html)** | Jun 28, 2026 | Conversation Explorer: real disk-mirrored folders replacing the side list, grid + sortable table views (tags, model, message count), peek, conversation tagging, and per-message model attribution. |
| **[1.0.5](https://helixailabs.github.io/Valence/2026/06/27/valence-1-0-5.html)** | Jun 27, 2026 | Smoother updates: the startup update prompt now appears, a robot animation shows the download, and old installers are cleaned up automatically. |
| **[1.0.4](https://helixailabs.github.io/Valence/2026/06/27/valence-1-0-4.html)** | Jun 27, 2026 | Lens and X-Ray reimagined as clean anchored windows over the canvas, plus a custom-lens authoring fix. |
| **[1.0.3](https://helixailabs.github.io/Valence/2026/06/26/valence-1-0-3.html)** | Jun 26, 2026 | Local AI on AMD & Intel GPUs (Vulkan) with CPU fallback, one-click in-app purchase, smarter defaults, and an in-app update fix. |
| **[1.0.2](https://helixailabs.github.io/Valence/2026/06/26/valence-1-0-2.html)** | Jun 26, 2026 | Interface polish, friendlier first-run, Ollama installed-model listing, manual Check for Updates, NVIDIA driver guidance. |
| **[1.0.1](https://helixailabs.github.io/Valence/2026/06/23/valence-1-0-1.html)** | Jun 23, 2026 | Installer packaging fix — bundles the complete app asset set. |
| **[1.0.0](https://helixailabs.github.io/Valence/2026/06/22/valence-1-0-0.html)** | Jun 22, 2026 | First public release. |

Full notes for every version live on **[Updates](https://helixailabs.github.io/Valence/updates/)**.

---

<sub>© 2026 Helix AI Labs · <a href="https://helixailabs.com">helixailabs.com</a> · help@helixailabs.com</sub>

