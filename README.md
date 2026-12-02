# MotionSites Backgrounds — Assets

Complete mirror of the animated background video library from https://motionsites.ai/backgrounds.

## Contents

| Folder | Files | Description |
|--------|-------|-------------|
| `videos/` | 79 | Seamless looping MP4 hero backgrounds (`<NN>-<title>.mp4`) |
| `sheets/` | 7 | Contact sheets for browsing the full library by eye |
| `previews/` | 10 | Animated GIF site previews of finished designs |

See [`INDEX.md`](./INDEX.md) for a full catalog with a mood/use-case description for every clip.

## Usage

```html
<video autoplay loop muted playsinline poster="...">
  <source src="videos/01-black-villa.mp4" type="video/mp4" />
</video>
```

## Notes

- All clips are designed for hero sections and leave deliberate negative space for headlines.
- `INDEX.md` tags each video with subject matter and the kind of product it suits (SaaS, AI, travel, etc.).
- Source catalog: [Motionsites-AI/claude-skill MEDIA.md](https://github.com/Motionsites-AI/claude-skill/blob/main/plugins/motionsites-web-builder/skills/motionsites-web-builder/media/MEDIA.md).

## License

Media is publicly hosted by MotionSites for use in their builder. Check motionsites.ai for terms before commercial redistribution.
