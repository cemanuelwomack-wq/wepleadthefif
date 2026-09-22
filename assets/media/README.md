# assets/media/

Drop your "See Our Work" video here as:

```
assets/media/fif-story.mp4
```

That's the exact filename `index.html` already looks for — once it's in
this folder, the placeholder poster on the site will play it automatically
as visitors scroll to that section. No code changes needed.

## Recommended specs

| Setting | Recommendation |
|---|---|
| Format | MP4 (H.264 video / AAC audio) |
| Resolution | 1280×720 or 1920×1080 |
| Length | 60–120 seconds |
| File size | Under ~30MB |

Keeping the file small keeps the page fast and keeps the git repo light —
GitHub blocks files over 100MB and gets sluggish well before that.

## Compressing a video down to size

If your source file (phone recording, Zoom call, screen capture) is
bigger than that:

**[HandBrake](https://handbrake.fr/)** (Windows, free, drag-and-drop)
1. Open HandBrake, drag your video in.
2. Preset: "Fast 1080p30" (or 720p30 for an even smaller file).
3. Under **Video**, set "Constant Quality" to around RF 24–26.
4. Click **Start Encode**, rename the output to `fif-story.mp4`, and drop
   it in this folder.

## Why self-hosted instead of YouTube

No YouTube logo, no autoplay recommendations, no third-party tracking
script loading on the homepage — just your own footage, playing quietly
as people scroll to it and pausing when they scroll past. The tradeoff:
keep the file small, since GitHub isn't a video CDN.
