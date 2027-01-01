# Hibr

**An interactive manga and comics reader for Arabic speakers learning English.**

Hibr connects words to the scene in which they appear. Readers can tap a word for an Arabic explanation, save its context, and revisit it through spaced repetition.

Built by **Abdulmajeed Alnasser** · [LinkedIn](https://www.linkedin.com/in/abdulmajeed-alnasser-300b88270/)

This repository is a public project showcase. The application source code and private deployment remain in a separate private repository.

![Hibr library showing the original Bridge at Dawn demo comic](assets/01-library.png)

## The problem

A dictionary definition can miss what a word means in a particular conversation. Switching between a comic and a translation tool also interrupts reading, and isolated word lists lose the original context.

Hibr brings lookup, context, and review into the reader. It combines locally extracted text with visual and chapter context, then keeps the saved meaning connected to the original sentence and scene.

## Reader experience

| Understand a word | Keep its context | Review it later |
|:---:|:---:|:---:|
| <img src="assets/03-word-context.png" width="250" alt="Mobile reader with an expanded Arabic explanation and an English example for bridge"> | <img src="assets/04-vocabulary.png" width="250" alt="Saved bridge and cross vocabulary with their original sentences"> | <img src="assets/05-practice.png" width="250" alt="Practice card showing a sentence, original scene, Arabic meaning, and FSRS review ratings"> |
| Tap for an Arabic meaning, scene explanation, and example. | Save the occurrence, rather than a spelling without context. | Recall the meaning using the sentence and scene, then rate the review. |

<details>
<summary>Desktop reader screenshot</summary>

![Desktop reader with word highlights and an Arabic context card](assets/02-reader.png)

</details>

## What I built

- **Interactive reading:** word-level highlights and lookup, page navigation, touch interactions, and desktop and mobile browser layouts.
- **OCR integration:** a Python pipeline using RapidOCR and Tesseract, with word coordinates mapped back to the source page.
- **Multimodal AI workflows:** vision-language model (VLM) integrations that use page imagery, dialogue, and prior chapter context to produce Arabic explanations. A separate text-based LLM workflow is also supported.
- **Reliable processing:** bounded batches, output validation, selective repair, saved checkpoints, and controlled retries. Processing can resume after an interruption when the input and configuration still match.
- **Translation comparison:** stored translation versions that can be compared and switched without replacing the original or resetting saved study cards.
- **Vocabulary practice:** occurrence-specific saved words, sentence and scene hints, local pronunciation through Piper, and FSRS-based review scheduling.
- **Backend and persistence:** a Node.js HTTP API and SQLite storage for the library, reading progress, vocabulary, review schedules, and processing state, shared across paired devices.
- **Usage controls:** provider selection, token and usage tracking where reported, and budget reservations for paid requests.

## How it works

```mermaid
flowchart TD
    A[Images, PDF, or comic archive] --> B[Library and page preparation]
    B --> C[Local Python OCR]
    C --> D[Text and word coordinates]
    B --> E[Page previews]
    D --> F[AI processing]
    E --> F
    G[Prior chapter context] --> F
    F --> H[Validate, repair, and checkpoint]
    H --> I[(SQLite)]
    I --> J[Interactive browser reader]
    J --> K[Saved word with sentence and scene]
    K --> L[FSRS review scheduling]
    L --> I
```

For visual translation, the selected VLM receives page previews alongside text and context after user confirmation. The text-only workflow uses extracted dialogue without page images. Cached explanations and vocabulary review do not require a new model request.

## Technology

| Area | Components |
|---|---|
| Frontend | JavaScript, HTML, CSS, responsive browser UI |
| Backend | Node.js, HTTP API, SQLite |
| Text extraction | Python, RapidOCR, Tesseract, OpenCV |
| AI | VLM and LLM API integrations; OpenAI, Google, Anthropic, and OpenRouter adapters |
| Learning | FSRS integration, contextual study cards, Piper pronunciation |
| Documents and archives | PDF.js, JSZip, CBZ/ZIP and image import |
| Verification | Node.js tests, Python validation, Playwright browser tests, GitHub Actions |

The project integrates existing OCR engines, pretrained models, FSRS, and speech synthesis. I built the application, data flow, provider adapters, persistence, and reader interactions around those components; I did not train the underlying models or invent the scheduling algorithm.

## Engineering checks and current scope

Tests cover provider response handling, chapter context, input/output matching, translation comparison, retry limits, restart recovery, and preservation of study data. Browser tests exercise reading interactions and practice flows. Provider simulations test application behavior without making live model calls.

Hibr is a working personal application with a private deployment. This showcase does not offer a public application login or publish the source code. Translation quality depends on the page, OCR, model, and context; this page makes no general accuracy or learning-outcome claim.

## About the demo assets

All screenshots were captured from the actual Hibr interface in an isolated local instance. **Bridge at Dawn** is an original comic fixture created for this showcase. Its word positions, Arabic explanations, and examples were hand-authored to demonstrate the interface. The screenshots are not an OCR or translation benchmark, and no live AI provider was called during capture.

Only public documentation, original demo artwork, and screenshots are included here. Application source, provider credentials, server addresses, user data, databases, and third-party comic pages are excluded.

The [original demo artwork](assets/demo-page.svg) and screenshots are included for viewing the project. All rights are reserved unless otherwise stated; this repository does not grant a license to the private application.
