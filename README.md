<p align="center">
  <a href="https://store.steampowered.com/app/5449760/?utm_source=github&utm_medium=readme"><img src="images/banner.png" alt="MYTHOS: Local Media Intelligence, with Mythy waving" width="100%"></a>
</p>

<h1 align="center">MYTHOS: Local Media Intelligence</h1>

<h3 align="center">An image organizer for people with thousands of saved pictures.<br>It looks inside your files, on your own PC.</h3>

<p align="center">
  <a href="https://store.steampowered.com/app/5449760/?utm_source=github&utm_medium=readme"><b>Get it on Steam</b></a> ·
  <a href="https://corruptedindustries.com/en/mythos"><b>Website</b></a> ·
  <a href="https://youtu.be/7uJw60jZ9J8"><b>Trailer</b></a> ·
  <a href="../../issues/new/choose"><b>Report a bug</b></a>
</p>

<p align="center"><sub>Built by one developer over the past year and sold on Steam for Windows and Linux.<br>The source code isn't public for now. Bug reports and feature requests are welcome here.</sub></p>

<img src="images/search.webp" alt="Typing 'cat sleeping on its back on a couch' in MYTHOS, opening that photo and browsing its look-alikes" width="100%">

## What it does

- **Describe a picture and find it.** Type *cat sleeping on its back on a couch*. The file can be called `IMG_20260530_200057.jpg`.
- **Tag a few pictures of one character and it suggests more.** Keep the right ones, remove the wrong ones. It is surest about well-known anime and game characters, and less sure about obscure ones.
- **Find a screenshot or a meme by the words in it.**
- **Find a video by a line someone says.** It opens at that moment.
- **Browse look-alikes, and clean up near-duplicates.** They are grouped, and you pick the one to keep.
- **Edit in the same place.** A photo editor with layers, background removal and upscaling, and a video editor with a multi-lane timeline.

| Find the words in a picture | Browse look-alikes |
|---|---|
| ![The words on a parking sign highlighted, with the line NO CAMPERS found](images/text-in-pictures.jpg) | ![A rainy neon street and pictures that look like it](images/look-alikes.jpg) |
| **Photo editor** | **Video editor** |
| ![A motorcycle with its background removed in the photo editor](images/photo-editor.jpg) | ![A motorcycle ride in the video editor timeline](images/video-editor.jpg) |

## Mythy

Mythy is the assistant. She lives on your desktop, and you ask her in your own words: *crop the black bars off these*. She shows you every file first, nothing changes until you press **Do it**, and **Undo** takes it back. Prefer a plain window? Chat Lab, inside the app, runs the same assistant.

![Mythy asks before she trims the black bars off four screenshots](images/mythy.jpg)

## Your library stays on your PC

- Indexing and search run on your computer and never upload anything.
- No account, no ads, no analytics, no subscription.
- Your files stay where they are. MYTHOS catalogs them in place, and edits are saved as new copies.
- The internet is used only for things you ask for: the AI models you pick at the first start, Web Assist, reverse image lookup and optional downloads. The [privacy notice](https://corruptedindustries.com/en/mythos/privacy) lists each one.

## What your PC needs

| | Minimum | Recommended |
|---|---|---|
| **Windows** | Windows 10 22H2, 64-bit | Windows 11 |
| **Linux** | Ubuntu 22.04, Debian 12, Fedora 36, SteamOS 3 or newer, 64-bit | Ubuntu 24.04, SteamOS 3 or similar |
| **Memory** | 8 GB | 16 GB |
| **Graphics** | Any card, Intel included (DirectX 11 on Windows). Light mode needs no NVIDIA card; the full models are much slower without one | NVIDIA with 8 GB. Driver 580 or newer on Windows, 525 or newer on Linux |
| **Storage** | 12 GB free on Windows, 16 GB on Linux, with light mode | 35 GB free on Windows, 40 GB on Linux, on an SSD, with the full models |

You choose the AI models at the first start, and they download once: about 2.5 GB for light mode, about 21 GB for the full set.

Network shares, removable drives and libraries over a million files aren't officially supported yet. The interface comes in English, Simplified Chinese, Russian, Spanish, Brazilian Portuguese, German, French and Japanese.

<details>
<summary><b>The AI models in the full set</b></summary>

| Job | Model | Licence |
|---|---|---|
| Search by meaning | SigLIP 2 So400m (Google) | Apache-2.0 |
| Tags | WD EVA02 Large v3 (SmilingWolf) | Apache-2.0 |
| Speech | Whisper large-v3 turbo (OpenAI) | MIT |
| Text in pictures | GLM-OCR (Z.ai) | MIT |
| Descriptions | Qwen3-VL 4B (Qwen) | Apache-2.0 |
| Text search | Qwen3-Embedding 0.6B (Qwen) | Apache-2.0 |
| Ranking | BGE reranker base (BAAI) | MIT |
| Mythy | Qwen3.5 9B (Qwen) | Apache-2.0 |

Light mode uses smaller ones. You can pick another model for each job in the app. The character-matching model downloads the first time you use it.

</details>

## Something went wrong?

1. Restart MYTHOS and check that Steam has updated it.
2. In **Settings**, run **Check database**, then **Export diagnostics**.
3. [Open a bug report](../../issues/new/choose) and attach the file. It leaves out your catalog and your pictures and hides your folder paths. Look through it first, because everything posted here is public.

Rather not post in public? Write to contact@corruptedindustries.com. For questions, there are also the [Steam discussions](https://steamcommunity.com/app/5449760/discussions/) and the [support page](https://corruptedindustries.com/en/mythos/support). Updates are announced in the [Steam news](https://store.steampowered.com/news/app/5449760).

---

<sub>MYTHOS: Local Media Intelligence and Mythy © Corrupted Industries. All rights reserved. Mythy's art is made with image generation. The screenshots show the real app on a demo library; in the short clip, the desktop around the app is recreated. ESP32-S3 pin layout in the clip: Espressif Systems, <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>.</sub>
