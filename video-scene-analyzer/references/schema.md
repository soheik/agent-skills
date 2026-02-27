# Analysis JSON Schema

## Top-level structure

```json
{
  "version": "1.1",
  "video": {
    "filename": "example.mp4",
    "duration_seconds": 125.5,
    "resolution": "1920x1080",
    "fps": 29.97
  },
  "analysis_metadata": {
    "overview_interval_seconds": 5,
    "total_scenes": 8,
    "analyzed_at": "2026-02-19T15:30:00Z"
  },
  "asset_library": [],
  "scenes": []
}
```

## Scene object

```json
{
  "scene_number": 1,
  "start_time": "0:00.0",
  "end_time": "0:15.2",
  "duration_seconds": 15.2,
  "content_summary": "A wide establishing shot of a city skyline at dusk. Buildings are silhouetted against an orange sky. No visible text or people.",
  "production": {
    "camera_angle": "eye-level",
    "shot_size": "extreme-wide",
    "camera_movement": "slow pan-right",
    "color_tone": "warm",
    "lighting": "natural",
    "tempo": "slow"
  },
  "text_overlay": {
    "placement": "lower-third",
    "content": "Tokyo, Japan"
  },
  "transitions": {
    "in": "fade-from-black",
    "out": "dissolve"
  },
  "notes": "Camera slowly pans right to reveal Tokyo Tower. Golden hour lighting."
}
```

## asset_library object

```json
{
  "id": "city-night-bg",
  "type": "background",
  "label": "City skyline at night, blue and purple gradient, tall buildings with lit windows",
  "style": "anime-illustration",
  "appears_in": [1, 3, 4, 5]
}
```

### Fields
- `id`: Kebab-case identifier, unique within the video. Short and descriptive.
- `type`: One of: `character`, `background`, `icon`, `ui-screen`, `photo`, `product`, `logo`, `decoration`, `text-graphic`, `effect`
- `label`: Human-readable one-line description. Include key visual traits (clothing, color, pose, size).
- `style`: One of: `anime-illustration`, `flat-design`, `realistic-photo`, `3d-render`, `hand-drawn`, `pixel-art`, `typography`, `mixed`
- `appears_in`: Array of scene_number values where this asset is used.

### Naming guidelines
- Characters with costume changes: separate entries (e.g., `student-summer`, `student-winter`)
- Same icon appearing multiple times: one entry with all scene numbers
- Background colors: only list if distinctive or changing (skip generic white/black)

### type reference

| type | Use for |
|------|---------|
| `character` | People, mascots, illustrated figures |
| `background` | Distinctive backdrops, patterns, gradients |
| `icon` | Symbols, pictograms (lightbulb, question mark, etc.) |
| `ui-screen` | App screenshots, web mockups, device frames |
| `photo` | Real photographs embedded in the video |
| `product` | Physical products, merchandise |
| `logo` | Brand logos, wordmarks |
| `decoration` | Confetti, cherry blossoms, sparkles, borders |
| `text-graphic` | Stylized text treated as a graphic element (not plain overlay) |
| `effect` | Motion graphics, transitions, animated shapes |

## Field details

### video (object, required)
- `filename`: Source video filename
- `duration_seconds`: Total duration in seconds
- `resolution`: Format "WIDTHxHEIGHT"
- `fps`: Frames per second (number)

### analysis_metadata (object, required)
- `overview_interval_seconds`: Interval used in Pass 1
- `total_scenes`: Number of scenes detected
- `analyzed_at`: ISO 8601 timestamp

### content_summary (string, required)
2-4 sentences describing what is visible. Include subjects, actions, setting, and any visible text.

### production (object, required)
All fields are strings. Use values from the tag table in SKILL.md. If a property changes mid-scene, use the dominant value and describe the change in `notes`.

### text_overlay (object, required)
- `placement`: One of: `none`, `lower-third`, `centered`, `top`, `full-screen`, `watermark`
- `content`: The actual text shown, or `null` if placement is `none`

### transitions (object, required)
- `in`: How this scene begins. `none` for the first scene.
- `out`: How this scene ends. `none` for the last scene.

### notes (string, optional)
Additional observations: mid-scene camera changes, notable visual effects, animation details, or production quality notes. Omit if nothing notable beyond what content_summary covers.

## text_overlay.content guidelines

Transcribe all visible text: titles, subtitles, captions, watermarks, on-screen graphics. If text is in a non-Latin script, transcribe in the original script. If partially obscured, transcribe what is visible and note with [...].
