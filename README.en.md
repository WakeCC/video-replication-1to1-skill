# 🎬 Video Replication 1:1 — Recreate viral short videos 1:1

[![skills.sh](https://skills.sh/b/WakeCC/video-replication-1to1-skill)](https://skills.sh/WakeCC/video-replication-1to1-skill)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-1-blue.svg)](skills/)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-green.svg)](https://skills.sh)

[中文](README.md) | **English**

> Don't throw a video at AI and say "reverse-engineer the prompt". Measure hard numbers, read coordinates, apply templates — that's replication.

An Agent Skill for recreating a reference short video 1:1. Install it, send your assistant a reference video (plus a person photo), and it works like an engineer: measures resolution/fps/exact duration/cut points, reads composition coordinates on a 10% grid, picks the micro-physiology or strong-verb template by shot type, dodges the video model's 5 hard pitfalls, and delivers a generation-ready prompt pack or the finished clip. Face-swap keeps the original outfit, action phase matches second by second, and the original music is pasted back on the final cut.

## 📦 Install

### Option 1: skills CLI (recommended)

```bash
npx skills add WakeCC/video-replication-1to1-skill
```

Global install (all projects):

```bash
npx skills add WakeCC/video-replication-1to1-skill -g
```

Or copy this link and send it to your AI to install itself:

```text
Please install this skill: https://github.com/WakeCC/video-replication-1to1-skill
```

### Option 2: manual copy

```bash
git clone https://github.com/WakeCC/video-replication-1to1-skill.git

# Claude Code
cp -r video-replication-1to1-skill/skills/video-replication-1to1 ~/.claude/skills/

# Codex / Cursor (.agents convention)
cp -r video-replication-1to1-skill/skills/video-replication-1to1 ~/.agents/skills/

# Muse
cp -r video-replication-1to1-skill/skills/video-replication-1to1 ~/workspace/custom-skills/
```

Prerequisites: `ffmpeg` locally (for forensics), and an assistant that can generate video (e.g. Meta Muse Video) or at least write prompts.

### Which AIs install directly, which need manual setup

**Direct install (send the link, or run the command):** Claude Code, Codex, Cursor, Muse, Gemini CLI, Windsurf, Cline and other local agents — they have a terminal and filesystem and can pull the repo themselves.

**Manual (web chat AIs):** Gemini web, ChatGPT web, Claude.ai web — no terminal, cannot install any skill. Instead: open this repo, copy the contents of `skills/video-replication-1to1/SKILL.md` to the AI, or upload the file, and it will follow the workflow.

## ⚡ 30-second quickstart

1. Install the skill (either way above)
2. Send the **reference video** and a **person photo**, paste:

```text
Recreate this video, replace the person with the one in the photo, deliver the final clip now.
Keep the original outfit: use the original first frame as canvas, swap only face and hair, lock print/neckline/cuffs.
Match action phase to the original second by second, no rushing, no compression, same duration.
Paste the original audio track back, aligned to the first beat.
Over 10s: split into segments, tail-frame continuity, reuse the lock paragraph verbatim, then stitch.
Lock the first frame first: generate and verify the first-frame image, then run video from it.
Deliver: final clip + small version + side-by-side comparison (replica left, original right, original face blurred).
```

3. Check three things: face likeness, outfit, action phase + music. If something is off, name the second — targeted rework fixes only that dimension.

No face-swap? Change line 1 to "Recreate this video, keep the person". Prompt pack only? Add "prompt pack only, Plan A + Plan B". Standalone copy in [PROMPT.txt](PROMPT.txt) (Chinese).

## 🧰 What's inside

| Content | Description |
|---|---|
| Core principle | Why reverse-prompting fails; empty-word → camera-instruction map |
| 4-step method | Measure → coordinates/flaws → tier templates → dodge 5 pitfalls |
| Micro-physiology template | Close-up/selfie, 1,200–3,500 chars, 7 sections |
| Strong-verb template | Full-body dance/multi-cut/segmented, 500–1,200 chars/segment, 6 sections |
| Prompt-pack format | Breakdown + Plan A first-frame + Plan B text-only + final gate |
| Face-swap, keep outfit | Original first frame as canvas, outfit anchors locked |
| Lock first frame | Verify first-frame image before video, stops face drift |
| Targeted rework | Same-second frame compare, fix 1–2 sections only |
| Default delivery | Final + small + side-by-side blurred comparison + original music |

## 🔍 How it works: 4 steps

1. **Measure hard numbers** — ffprobe for aspect/fps/exact duration; export first frame, 2fps contact sheet, 10% grid, 16k audio; cut points and beat peaks. Half a second off breaks the beat.
2. **Read coordinates and flaws** — head-top %/eye-line %/shoulder % off the grid, 2–3 constant anchors against face drift; reverse-engineer grain, motion blur, uneven blinks; reject watermark/sticker/blink frames.
3. **Tier by shot type** — close-ups use micro-physiology, full-body/multi-cut use strong-verb. Longer prompts are not closer prompts; wrong tier fails.
4. **Dodge 5 pitfalls** — non-ASCII filename HTTP 400 (image before text); 10s hard cap (split at cuts, tail-frame continuity, verbatim lock, full-duration coverage); original song can't be uploaded (paste audio back in post); native 720p/24fps, don't demand 4K; remove small bags and mirror walls for dance.

## 📝 Templates

- **Micro-physiology**: lock frame 0 → opening coordinates → bone structure/skin/anchors → scene/light/flaws → per-second micro-actions (eyes → lids → head → hair) → sound → negative list
- **Strong-verb**: subject lock (verbatim across segments) → scene/light → camera/edit logic → beat timeline → sound + BPM → negative list

Full template text in [SKILL.md](skills/video-replication-1to1/SKILL.md) (Chinese).

## ❓ FAQ

**Why did the outfit change?** Replication regenerates, it doesn't copy pixels; a regenerated first frame redraws clothes. Fix: original first frame as canvas, swap only the face, lock print/neckline/cuffs as anchors.

**Why is the music wrong?** Video models can't take the original song, and naming it doesn't reproduce it. Generate with a same-BPM beat, then paste the original audio track back aligned to the first beat — the default delivery here.

**Face drift?** Lock the first frame: generate and verify it first, then run video from it; write 2–3 constant anchor details.

**Action faster than the original?** Align the timeline phase second by second, state "do not rush", match total duration, retime in post if needed.

**Over 10 seconds?** Split at cut points, even-split single takes with full coverage, tail-frame continuity, verbatim lock paragraph, ffmpeg concat to stitch.

**First-frame upload error?** Non-ASCII filenames trigger HTTP 400. Use ASCII names, image before text.

**4K 60fps?** Native cap is ~720p/24fps; demanding more wastes prompt weight. Write rhythm in real seconds, upscale in post.

**Watermark/sticker in the original?** Generate a clean first frame first; never upload the raw frame.

**When not to use?** Long Mandarin dialogue, 20s+ group dance, mirror + hand magic, native 4K commercial delivery.

## 📁 Repo structure

```text
video-replication-1to1-skill/
├── README.md                        # Chinese
├── README.en.md                     # This file
├── PROMPT.txt                       # One-line starter prompt
├── LICENSE                          # MIT
└── skills/
    └── video-replication-1to1/
        └── SKILL.md                 # The skill itself
```

## 🙏 Credits

Method from Eric [@LiEvancool](https://x.com/LiEvancool), "Recreating viral videos 1:1 with Muse — 10 cases, 4 steps, 5 pitfalls": <https://x.com/LiEvancool/status/2129942885785325971>

This repo packages that method as an installable skill, plus face-swap-keep-outfit, lock-first-frame, and default-delivery rules from practice. Use public videos for structure/camera-language reference only; respect creators' rights; don't clone anyone's face or voice for commercial use.

## 📄 License

[MIT](LICENSE)
