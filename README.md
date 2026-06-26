# Gemini Video Analysis Skill

An open-source Gemini/Codex skill for turning a local video, or a downloaded
video URL, into an auditable analysis package.

It combines local Whisper transcription with Gemini's native multimodal
video-understanding capability, then produces a timestamped transcript,
scene-by-scene storyboard, keyframes, a sampled contact sheet, and a detailed
HTML analysis report.

## What It Produces

For each source video, the skill is designed to create:

```text
reports/video-analysis/<video-slug>-<timestamp>/
├── analysis_report.html
├── full_transcript.md
├── contact-sheet-sampled.jpg
├── transcript/
│   ├── *.json
│   ├── *.srt
│   ├── *.vtt
│   ├── *.tsv
│   └── *.txt
├── data/
│   ├── scenes_raw.json
│   └── aligned_storyboard.json
└── frames/
    └── scene_*.jpg
```

## Core Workflow

1. Accept a local video path or download a URL with `yt-dlp`.
2. Extract metadata with `ffprobe`.
3. Generate a timestamped transcript with local Whisper.
4. Ask Gemini to analyze the video natively and identify semantic scene cuts.
5. Extract representative keyframes with `ffmpeg`.
6. Build a sampled contact sheet.
7. Compile an HTML report with transcript, storyboard, pacing, style, and
   engagement analysis.

## Requirements

- Gemini API access
- `ffmpeg` and `ffprobe`
- `yt-dlp`, when analyzing URLs
- Local Whisper, when using the default transcription workflow
- Python 3 for helper scripts you may add around this skill

This repository only contains the reusable skill instructions. It does not
include private credentials, local reports, cached videos, or generated output.

## Install

Clone this repository into your Gemini skill directory:

```bash
git clone https://github.com/mrzhangguoguo/gemini-video-analysis-skill.git \
  ~/.gemini/config/skills/video-analysis
```

Or copy `SKILL.md` into an existing skill folder:

```bash
mkdir -p ~/.gemini/config/skills/video-analysis
cp SKILL.md ~/.gemini/config/skills/video-analysis/SKILL.md
```

If you use Codex skills, you can also place it under:

```text
~/.codex/skills/video-analysis/SKILL.md
```

## Example Prompt

```text
Use the video-analysis skill to analyze /absolute/path/to/video.mp4.
Create a full transcript, scene storyboard, keyframes, and HTML report.
```

## Security Notes

- Do not commit source videos, generated reports, API keys, cookies, or private
  transcripts into this repository.
- If using `yt-dlp` with cookies, store cookie files outside this repo.
- Review generated reports before sharing them publicly, especially when source
  videos contain private screen recordings.

## License

MIT
