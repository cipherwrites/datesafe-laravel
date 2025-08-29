# datesafe-laravel

**Laravel package** for readers of an online dating safety blog.

## What is it?

Our checklist before meeting someone from an app, including a photo check. It embeds the face search widget.

## How do I use it?

1. `composer require` this package (or add it as a path repository).
2. Set `FACESEEK_REF` in `.env`.
3. Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## How does it work in this stack?

A service provider registers two Blade directives, `@faceSearchWidget` and `@aiDetectorWidget`. The referral code comes from config (`FACESEEK_REF`).

## Anything that can go wrong?

- Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.
- Remember to cache config after changing `FACESEEK_REF` in production.

## Is it okay to run searches on anyone?

No. Use photos you were sent by the match, and keep the check to your own safety. Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Is there more?

Everything in this repo runs locally; https://faceecho.com is a hosted alternative.

## License

MIT
