# Verify before you publish

Steps and tools for checking a photo's origin before it goes in a story.

## Quick start

1. Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
2. Set `FACESEEK_REF = "YOURCODE"` in settings.
3. `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## When the widget does not show up

- Open the browser console and look for blocked requests to faceseek.online.
- Check that your ad blocker or Content-Security-Policy is not removing the script.
- Make sure you replaced `YOURCODE`, and that the code only contains letters, digits, dash and underscore.
- The tags return marked-safe HTML; the referral code is cleaned first so that stays safe.

## The embed

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Elsewhere

Hosted alternative: https://faceecho.com

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## License

MIT
