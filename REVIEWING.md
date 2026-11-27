# Reviewing skin submissions

Submissions arrive as issues labelled `skin submission`. Nothing is checked automatically.

1. Download the zip from the issue and open `skin.json`.
2. Look it over: valid JSON, a name and the five colours, only pictures and fonts, nothing too large.
3. Check that any fonts or pictures look like something the author can share.
4. If you can, copy the folder into `Skins` on a player and try it.
5. Add the zip to `skins/` and any screenshots to `previews/`.
6. Add an entry to `skins.json`:

```json
{
  "id": "ember",
  "name": "Ember",
  "author": "Their name",
  "description": "Their description.",
  "palette": { "bg": "#1B1410", "text": "#FFF4E6", "muted": "#C9B8A6", "dim": "#8F7F70", "accent": "#FF9F43" },
  "previews": ["previews/ember-1.png", "previews/ember-2.png"],
  "zip": "skins/Ember.zip"
}
```

7. Commit, then comment on the issue and close it. To turn a skin down, say why and close it.
