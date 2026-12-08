# DXM 2 - The Relay Wiki v4

Static site. No build step. Everything the page needs is in this folder.

```
index.html              the whole wiki (text, styles, scripts, dictionary, Net feed)
.nojekyll               tells GitHub Pages to serve the files as they are
assets/banner.webm      banner video
assets/banner.mp4       banner video (fallback for Safari/iPhone)
assets/poster.jpg       banner still + page background
assets/fonts/title.woff2, body.woff2
assets/radio/01.mp3 ... 07.mp3   Upside Radio
```

## Upload to GitHub Pages
1. Make a NEW repository (e.g. `dxm-wiki`), so this doesn't replace your portfolio.
2. Add file > Upload files. Drag everything INSIDE this folder into the box:
   `index.html`, `.nojekyll`, `README.md` and the whole `assets` folder.
   Dragging the folder keeps `assets/fonts` and `assets/radio` intact.
   (The "choose your files" picker can't select folders, which is what breaks the video and songs.)
3. Commit. Then Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
4. Wait a minute or two, then open `https://<your-name>.github.io/dxm-wiki/`.

## If the video or songs still don't play
- In the repo you should see `assets/radio/01.mp3` exactly like that (lowercase folder names).
- Open `https://<your-name>.github.io/dxm-wiki/assets/radio/01.mp3` directly. It should play.
  - 404 = the file isn't at that path. Re-upload the `assets` folder by dragging it.
  - A page of text starting `version https://git-lfs` = the repo stored the file with Git LFS,
    which GitHub Pages can't serve. Remove the LFS rule from `.gitattributes` and upload again.
- The radio now also tells you on the strip what's wrong ("RADIO OFFLINE · ..."), and it will still
  find the files if they ended up in the repo root instead of `assets/radio/`.
