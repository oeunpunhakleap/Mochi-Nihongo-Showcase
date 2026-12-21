<div align="center">

# 🍡 Mochi Nihongo · もち日本語

**From a single word to a Japanese sentence, one card at a time.**

<a href="https://oeunpunhakleap.github.io/Mochi-Nihongo-Showcase/"><img src="https://img.shields.io/badge/%E2%96%B6%20%20Launch%20live%20demo-FFDA60?style=for-the-badge" alt="Launch live demo" height="40"></a>

[Quick start](#try-the-demo) · [Mobile tour](#mobile-tour) · [How it works](#how-it-works) · [Credits](#credits)

<img src="picnic.png" width="100%" alt="A revealed strawberry flashcard showing 苺, いちご and four review intervals">

</div>

I built Mochi Nihongo to practice the part of studying Japanese that I find easy to skip — using a word in a sentence after memorizing it. This standalone demo takes you from **苺** (*ichigo*, strawberry) to **公園で苺を食べます** (*I eat strawberries in the park*).

## Try the demo

1. [Open the live demo](https://oeunpunhakleap.github.io/Mochi-Nihongo-Showcase/) in your browser. No download or sign-in needed.
2. Start with **Picnic**. Say the word aloud, tap the card to reveal its meaning, then choose a rating.
3. Switch to **Build it**. Tap the four pieces in order and listen to the sentence. Try **Seaside** for a second challenge.

**Prefer an offline copy?** Open [index.html](./index.html), click **Download raw file**, then open the saved file in your browser. The live demo and the downloaded copy keep separate progress.

> **Audio tip** · Listen uses your browser’s speech synthesis. Japanese voice availability and offline playback depend on your device. The reading exercises work without audio.

## Mobile tour

| Vocabulary | Build it |
| :---: | :---: |
| <img src="words.png" width="310" alt="Seaside vocabulary with kana, meanings and listen buttons"> | <img src="sentence.png" width="310" alt="An in-progress Japanese sentence about looking at the moon by the sea"> |
| Search for *moon*, *つき* or *月*. | Put the place first. What comes after 月? |

<details>
<summary>Check the seaside sentence</summary>

**海で月を見ます。** · *Umi de tsuki o mimasu.* · I look at the moon by the sea.

**海で** tells us where the action happens. **月を** identifies what we look at. **見ます** gives the action.

</details>

## How it works

- **Review scheduling** — Each rating sets a due time for the word. Again waits one minute, Hard five minutes, Good one day and Easy four days. Check for reviews when the set is complete.
- **Search** — A single filter matches Japanese spelling, kana or English as you type.
- **Sentence practice** — The builder checks each selection, offers a hint on mistakes and lets you restart.
- **Local progress** — Stars and review times are saved in browser storage when available. They stay on that device and browser.

Built with **HTML, CSS and vanilla JavaScript**. There is no build step, backend or account requirement. For development, run `python -m http.server 8000 --bind 127.0.0.1` from the project folder and open [localhost:8000](http://localhost:8000).

## About the full project

The full study app covers 25 lessons, 1,076 vocabulary entries and 149 grammar examples. This public edition has two original lessons, eight words and two sentence challenges. All screenshots above show the public edition. The full study materials, illustrations and recorded narration remain private.

## Credits

- **[Punhakleap Oeun](https://github.com/oeunpunhakleap)** — project direction and learning design. Developed with assistance from OpenAI’s ChatGPT.
- **[3A Corporation](https://www.3anet.co.jp/np/en/resrcs/230074/)** — studying *Minna no Nihongo Shokyu I* inspired the original lesson-based workflow. This is an independent project.
- **[Noto Emoji](https://github.com/googlefonts/noto-emoji)** — emoji appearance in the screenshots. The demo uses your device’s own emoji font.
- **Mitsuki** inspired the full app’s narration style. The private edition uses [AI声優-金苗 (Kanae)](https://hub.aivis-project.com/aivm-models/1a322ad9-6b7e-4a6d-8d0b-c4cd264538dc?owner=aiseiyu), with source voice by 琴香 (Kotoka). This demo uses browser speech synthesis only.
