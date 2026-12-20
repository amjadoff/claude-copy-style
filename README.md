<p align="center">
  <img src=".github/assets/banner.png" alt="Copy any video's editing style with Claude: paste a video, get its style card, get a brand new video in that look" width="100%">
</p>

<p align="center"><b>Paste a video you love. Get its style card. Get a brand new video in that look.</b></p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="GUIDE-AR.md">الدليل بالعربي</a> ·
  <a href="https://www.instagram.com/amjad.mp4/">Instagram</a>
</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Claude%20Code-skill-D97757?style=flat" alt="Claude Code skill"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-supported-22D3EE?style=flat" alt="macOS, Windows and Linux">
  <img src="https://img.shields.io/badge/price-free-brightgreen?style=flat" alt="Free">
  <a href="GUIDE-AR.md"><img src="https://img.shields.io/badge/%D8%A7%D9%84%D8%AF%D9%84%D9%8A%D9%84-%D8%A8%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A-A5B4FC?style=flat" alt="Arabic guide"></a>
  <a href="https://www.instagram.com/amjad.mp4/"><img src="https://img.shields.io/badge/follow-@amjad.mp4-E4405F?style=flat&logo=instagram&logoColor=white" alt="Follow @amjad.mp4 on Instagram"></a>
</p>

> [!TIP]
> **جاي من انستغرام؟** أهلاً فيك 👋 الدليل بالعربي خطوة بخطوة هون: **[GUIDE-AR.md](GUIDE-AR.md)**

You found a reel, a YouTube video or a TikTok whose editing you love, and you want your videos to look like that. **Copy Style** is a skill for Claude Code that does exactly that: Claude studies the video frame by frame like an editor would, writes down what makes the style, with real numbers, then builds a brand new example video in that style to prove it got it.

No editing skills. No code. Claude does the work and tells you anything you need to do in plain words.

## Features

- 🎨 **Exact colours.** The real palette, pulled from the video as hex codes you can reuse anywhere.
- 🔤 **Type and layout.** The fonts, sizes and where everything sits on screen.
- 🎞️ **Motion you can measure.** How things come in and go out, read at 12 stills a second so the speed is counted, not guessed.
- ⏱️ **Cut rhythm.** How often it cuts, and where the beats land.
- ✨ **Signature moves.** Up to three tricks that make this editor's style theirs.
- 🎬 **A brand new example.** Up to 20 seconds, new words and new graphics in that style. Your topic, their look.
- 🔒 **Stays on your computer.** Nothing gets uploaded, and the example never reuses the original's footage, words, logos or people.

## Quick start

**1. Open Claude Code** (the Code tab in the Claude desktop app, or `claude` in a terminal) and paste:

```text
Install the copy style skill from https://github.com/amjadoff/claude-copy-style for me, then check my computer is ready.
```

Claude downloads it, checks your computer, and walks you through anything missing (about 5 minutes, once).

**2. Give it a video:**

```text
Copy this style: https://www.youtube.com/watch?v=...
```

Or drag a video file into the chat and say *"copy this style"*. Claude asks what the example should be about, then gets to work. Give it 15 to 30 minutes.

**3. Get your two files:**

| File | What it is |
| --- | --- |
| `style-card.md` | One page naming the style: colours, fonts, motion, rhythm, layout and signature moves |
| `renders/example.mp4` | A brand new video of up to 20 seconds, made in that style |

## How it works

<p align="center">
  <img src=".github/assets/how-it-works.png" alt="1. Paste a video. 2. Claude reads the style frame by frame. 3. Get a brand new video in that look." width="100%">
</p>

1. **Brings the video in.** Downloads the link (or reads your file) and takes up to one minute of it, the first minute unless you name a part.
2. **Reads it frame by frame.** Claude can't watch video, so it reads it as sheets of stills: one every second first, then 12 a second through each moment that matters. It measures the cuts and pulls the real colours.
3. **Writes the style card.** The look, the motion, the rhythm, the layout and up to three signature moves, with real numbers.
4. **Builds the example from scratch** with [HyperFrames](https://github.com/heygen-com/hyperframes), a free open-source tool that turns web pages into video. It checks stills of its own work against the original before it renders the MP4.

Want a tweak? Just say it: *"make the text bigger"*, *"use my brand colours"*, *"faster"*. Claude changes it and renders again.

## Requirements

| You need | Notes |
| --- | --- |
| **Claude Code** | Comes with a paid Claude plan |
| **A Mac, Windows PC or Linux** | Any recent computer |
| **A video whose style you want** | A YouTube, Instagram or TikTok link, or a video file |
| **Node.js, ffmpeg, yt-dlp** | Free tools. If they're missing, Claude installs them with you (yt-dlp only for links) |

## Things to say

| Say this | What happens |
| --- | --- |
| `Copy this style: <link>` | Studies the video and makes the style card and example |
| `Copy the style from 0:30 to 1:20` | Studies that part instead of the first minute |
| `Make the example about my coffee shop` | Uses your topic for the new video |
| `Use my brand colours: #111111 and #F5C518` | Remakes the example with your colours |
| `Faster cuts` / `bigger text` | Changes the example and renders again |

## FAQ

<details>
<summary><b>Do I need to know video editing or code?</b></summary>
<br>
No. You paste a video and talk to Claude in normal words. It explains anything you need to do, one step at a time.
</details>

<details>
<summary><b>Will it edit my own videos?</b></summary>
<br>
Not this free version. It copies a style and proves it with one new example video. It doesn't touch your footage.
</details>

<details>
<summary><b>Is it copying someone else's video?</b></summary>
<br>
It copies the <b>style</b>, not the content. The example is built from scratch with new words and graphics, and never uses the original's footage, words, logos or people.
</details>

<details>
<summary><b>An Instagram or TikTok link won't download.</b></summary>
<br>
Those sites sometimes block downloads. Save the video to your computer and drag the file into Claude Code instead.
</details>

<details>
<summary><b>How long does it take?</b></summary>
<br>
About 5 minutes of setup the first time. After that, 15 to 30 minutes per video.
</details>

<details>
<summary><b>Does it cost anything?</b></summary>
<br>
The skill is free and MIT licensed. You need a paid Claude plan to use Claude Code.
</details>

## What this free version doesn't do

It copies a style and proves it with one example. It doesn't:

- edit your own videos or put the style on your footage
- save the style as a preset that edits every video you make
- study a whole video (one minute at a time here)
- cut, caption, add sound effects or music, or work inside Premiere, Final Cut, DaVinci Resolve or CapCut

For more skills like this, follow **[@amjad.mp4](https://www.instagram.com/amjad.mp4/)** on Instagram. A new one every week.

## Other ways to install

- **Cloned this repo?** Open Claude Code inside the folder and the skill is ready. Paste a video.
- **By hand:** copy `.claude/skills/copy-video-style` into `~/.claude/skills/` (on Windows: `C:\Users\<you>\.claude\skills\`). It's then there in every Claude Code session.

## Troubleshooting

Tell Claude what happened. It knows how to fix the usual problems: a missing tool, a blocked download, a failed render. The full check it runs is:

```bash
node style.mjs check
```

## For Claude: installing this skill

1. Download this repo: `git clone --depth 1 https://github.com/amjadoff/claude-copy-style ~/claude-copy-style` (no git? download `https://github.com/amjadoff/claude-copy-style/archive/refs/heads/main.zip` and unzip it there).
2. Copy `.claude/skills/copy-video-style` from it to the user's personal skills folder, `~/.claude/skills/copy-video-style`, so it works in every project. Ask first.
3. Read `~/.claude/skills/copy-video-style/SKILL.md` and do its Step 1 (the setup check) right away, in this session.
4. To update later: pull (or download) again and copy the folder over the old one.

## Credits

Made by **Amjad** ([@amjad.mp4](https://www.instagram.com/amjad.mp4/)). Rendering by [HyperFrames](https://github.com/heygen-com/hyperframes) (Apache 2.0). Downloads by [yt-dlp](https://github.com/yt-dlp/yt-dlp).

## License

[MIT](LICENSE). Not affiliated with Anthropic. Copy styles, not content: use what you make on your own videos.

<p align="center">
  <br>
  If this helped you, give it a ⭐ so more creators find it.
</p>
