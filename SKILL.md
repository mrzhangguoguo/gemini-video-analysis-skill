---
name: video-analysis
description: Analyze local video files in the video-exp project using Gemini's native multimodal video-in capabilities. Generates a complete timestamped transcript, scene-by-scene visual-change storyboard, transcript-to-shot alignment, and a detailed HTML report (covering video style, pacing, strengths, and engagement). Use when the user asks to analyze, dissect, transcribe, storyboard, reverse-engineer, or learn from a video.
---

# Video Analysis (Gemini-Native Version)

Use this skill to turn a local video into an auditable analysis package. This skill utilizes a **hybrid approach**: it first uses local Whisper for robust, high-fidelity transcription to obtain accurate textual context, and then **natively leverages Gemini's multimodal video-in capabilities** to perform deep content-level analysis, detect semantic scene cuts, and analyze pacing, aligning everything into a readable HTML report.

## Default output contract

Create one output folder per source video unless the user specifies otherwise:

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

If continuing a single active analysis run, it is acceptable to reuse `reports/video-analysis/` directly, but keep all artifacts auditable.

## Core workflow

### 0. Preflight & Video Acquisition

- **If the input is a URL (e.g., YouTube, Bilibili, or other stream platforms)**:
  - Download the video locally using `yt-dlp`. Downloading is mandatory because:
    1. Gemini developer APIs require passing binary file data (via File API or GCS) rather than raw external streaming links.
    2. Local files are required by `ffmpeg` to extract frame screenshots at designated timestamps for the final storyboard report.
  - Target a maximum resolution of 720p or 1080p to reduce file upload size, latency, and token consumption, while maintaining OCR/text legibility.
  - Run:
    ```bash
    yt-dlp -f "bestvideo[height<=720]+bestaudio/best[height<=720]" \
      --merge-output-format mp4 \
      -o "$OUT/source.mp4" \
      "$URL"
    ```
  - Point `$VIDEO` to the downloaded `$OUT/source.mp4`.
- **If the input is a local video path**:
  - Confirm the path exists, and point `$VIDEO` to it.
- Derive a short slug from the file name/URL.
- Create output directories: `transcript/`, `data/`, `frames/`.

### 1. Extract video metadata

Use `ffprobe` to capture duration, video size, frame rate, audio codec, and audio channels:

```bash
ffprobe -v error \
  -show_entries format=duration:stream=index,codec_type,codec_name,width,height,r_frame_rate,avg_frame_rate,sample_rate,channels \
  -of json "$VIDEO"
```

Use the metadata in the report summary.

### 2. Generate timestamped transcript (Whisper)

Use local Whisper to generate the baseline transcript. Having this accurate text context allows the model to perform deeper content-level analysis in the next step.

Preferred baseline:

```bash
whisper "$VIDEO" \
  --model small \
  --language Chinese \
  --task transcribe \
  --output_dir "$OUT/transcript" \
  --output_format all \
  --verbose False
```

Guidelines:
- Prefer `small` or better for Chinese technical videos. Use `base` only as a fallback.
- Always keep the raw Whisper JSON. Cleaned text should be a derived artifact.
- Apply obvious terminology cleanup for known technical words (e.g., `Codex`, `Gemini`, `Antigravity`, `Remotion`).

### 3. Gemini Deep Native Multimodal Analysis (The Core Step)

Upload or reference the video directly to Gemini via its native video-in capability, **AND** provide the Whisper-generated transcript as context.

Ask the model (Gemini) to perform a unified temporal-spatial sweep of the video to produce:
1. **Deep Content & Narrative Analysis**: Use the provided Whisper transcript to understand the logical flow, arguments, and narrative structure. Provide corrections to the transcript if the visual context clarifies ambiguous spoken words.
2. **Semantic Scene & Visual Cut Detection**: Natively reason about visual changes (page transitions, code execution, UI state shifts, results appearing) using Gemini's space-time attention. Identify:
   - Timestamp of each scene cut.
   - Chapter/scene title or label.
   - Detailed visual description of what changed on screen.
   - Audio/speech alignment (which spoken segments from the Whisper transcript overlap this visual state).

Save the raw analysis mapping from this native inference step into `data/scenes_raw.json` and `data/aligned_storyboard.json`.

### 4. Target Keyframe Extraction (Ffmpeg-assisted)

Once Gemini has identified the precise timestamps of scene changes and key visual states:
- Generate and run `ffmpeg` commands to extract one representative keyframe per scene at those specific timestamps.

For example, for a scene cut identified at `00:01:23.45`, extract the frame:

```bash
ffmpeg -ss 00:01:23.45 -i "$VIDEO" -vframes 1 -q:v 2 "$OUT/frames/scene_<index>.jpg"
```

- Ignoring cursor-only motion is preferred; focus on meaningful state changes.
- Ensure all keyframe paths match the `scene_*.jpg` format.

### 5. Build a sampled contact sheet

Create `contact-sheet-sampled.jpg` from the representative keyframes using local tools (like ImageMagick or a quick python script) to display visual rhythm, style, and transitions.

### 6. Produce the HTML report

Compile `reports/video-analysis/<video-slug>-<timestamp>/analysis_report.html`. The report must include:
- Source video path and metadata.
- Method summary: stating that Gemini's native multimodal video-in API was used for zero-hop transcript and semantic scene detection.
- KPI cards: duration, segment counts, scene count, average scene duration.
- Full transcript with timestamps (also export to `full_transcript.md` and standard sub-files under `transcript/` using the text generated natively by Gemini).
- Shot-by-shot storyboard table matching the keyframe thumbnail, timestamp, visual description, and overlapping spoken text.
- Comprehensive style, pacing, and engagement analysis (连续爆点, 干货价值, 情绪价值, 信任建立, 结果展示, 互动与收藏, 节奏机制).

### 7. Completeness check

Before finalizing, verify:
- HTML exists and is non-empty.
- `full_transcript.md` and sub-formats (`.json`, `.srt`, `.vtt`) exist.
- `aligned_storyboard.json` is generated.
- All extracted keyframes exist under `frames/` and match the scene table timestamps.

## Video-to-Code Specific Guidelines (e.g., Remotion / Frontend Recreation)

If the user wants to "recreate" or "imitate" the video's design/animation:
- Pay special attention to camera motion, ease curves, zoom/pan transitions, and audio-visual synchronization timestamps natively analyzed by Gemini.
- Detail these parameters in a dedicated section of the HTML report to prepare for the subsequent coding agent task.
