# Reviewing skin submissions

Submissions arrive as issues labelled `skin submission`. Nothing is checked automatically, and nothing appears on the site until you add it.

1. Download the zip from the issue and unzip it. Open `skin.json`.
2. Look it over: valid JSON, a name and the five colours, only pictures and fonts, nothing too large.
3. Check that any fonts or pictures look like something the author can share.
4. If you can, copy the folder into `Skins` on a player and try it.
5. Add the skin's folder as `skins/<Name>/` (so `skins/<Name>/skin.json` exists).
6. Add `gallery/<Name>/` with their screenshots named `1.png`, `2.png`, ... in the order to show them. Skins with their own layouts or fonts need screenshots, because the site can only draw a colour preview.
7. The name, author and description on the site come from the skin's own `skin.json`. If the author or description is missing, add `"author"` and `"description"` to it (use what they wrote in the issue).

8. Commit. The skin shows up on the site within about ten minutes. Comment on the issue and close it. To turn a skin down, say why and close it.

The folder name is the skin's id on the site, so keep it short and unique. The skin's display name comes from `name` in its `skin.json`.
