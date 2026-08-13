# Mahesh Boopathi — Video Editor Portfolio

Only `index.html` matters now — your photo is embedded directly inside it (as base64), so the file works fully standalone. `profile.jpg` is included alongside just as a plain copy of the original photo for your records; the page doesn't load it separately.

Open `index.html` in a browser to preview it any time — no build step needed.

## Your 5 videos are now wired in

The "My Edits" section is connected to the 5 files from your Drive "Edit" folder: **DR Doom**, **MS Dhoni — Movie Cut**, **Soorarai Pottru — Cut**, **Pro Editors Club**, and **Sarpatta Parambarai**. Clicking the play button loads a Google Drive player right on the page.

**Before this works for visitors, you must change sharing on each of the 5 files** (they're currently private — only you can view them):
1. Open Google Drive, right-click the video file.
2. Click **Share**.
3. Under "General access", change it from "Restricted" to **"Anyone with the link"**.
4. Make sure the role is set to **Viewer**.
5. Repeat for all 5 files.

Until you do this, the embedded player will show an access-denied screen. The "Open in Drive →" link under each card is a fallback that opens the file directly — same sharing requirement applies there too.

**Heads up on load times / cost:** these files are hosted on your personal Drive, which works fine for a portfolio but isn't built for high-traffic video serving — large files may load slowly for visitors on slower connections, and very high traffic could bump into Drive's bandwidth limits. If the site starts getting a lot of visitors, moving these to YouTube (see below) is more reliable long-term.

## Tool logos

- **CapCut** and **DaVinci Resolve**: embedded directly in `index.html` (base64), using the exact logo files you provided — no internet connection needed for these, and nothing external to break.
- **Premiere Pro** and **After Effects**: still load live from Adobe's own official CDN each time the page opens. If you'd rather have these embedded the same way as the other two, send me the two logo image files and I'll swap them over.

## Adding / swapping a video in "My Edits"

Each project is one block in `index.html` inside `<div class="edits-grid">`. A block looks like this:

```html
<div class="edit-card" data-cat="cinematic">
  <div class="edit-thumb">
    <span class="edit-cat-tag">Cinematic Edits</span>
    <a href="#" class="play-btn" aria-label="Watch project"></a>
    <span class="edit-index mono">01</span>
  </div>
  <div class="edit-body">
    <div class="edit-title">Project Title 01</div>
    <p class="edit-desc">Add a short description of this edit — story, mood, or the brief you worked to.</p>
    <a href="#" class="edit-watch">Watch Project →</a>
  </div>
</div>
```

To update one:
1. Change `Project Title 01` and the description text.
2. Set `data-cat` to one of: `cinematic`, `movie`, `reels`, `motion`, `shortform` — this is what the filter buttons above the grid use.
3. Put your video's link in **both** `href="#"` spots (the play button and "Watch Project").

To add a 6th, 7th, etc. project: copy a whole `<div class="edit-card">...</div>` block and paste it after the last one, then edit its text and link.

## Where should the actual video files live?

Browsers can't play a video straight out of Google Drive or a phone gallery inside a plain webpage — the video needs a URL. Once your portfolio is live, pick one of these:

**Option A — YouTube (recommended, easiest to maintain)**
1. Upload the edit to your YouTube channel (unlisted is fine if you don't want it public yet).
2. Copy the video URL.
3. Paste that URL into the `href="#"` on that project's play button and "Watch Project" link — clicking will open the video.
   *(If you'd rather have it play inline on the page instead of opening YouTube, tell me and I'll swap that card to an embedded player.)*

**Option B — Host the video files yourself**
If you're publishing through Netlify, Vercel, GitHub Pages, etc., you can drop `.mp4` files into the same folder as `index.html` and point `href` (or a `<video>` tag) straight at the filename — ask me and I'll wire up an inline player for that.

## Updating the thumbnail

Right now each card uses a styled placeholder (no image) so nothing looks broken while you're still adding real thumbnails. To use a real thumbnail image later, drop the image file next to `index.html` and I can update the `.edit-thumb` block to show it — just tell me the filenames.

## Publishing the site

Any static host works, for example:
- **Netlify / Vercel** — drag the folder (containing `index.html` and `profile.jpg`) into their dashboard.
- **GitHub Pages** — push the folder to a repo and enable Pages in settings.

Once it's live, come back any time and ask me to add a new video, change text, or adjust the design — send me the new project's title, category, description, and video link, and I'll update the file for you.

## Things to double-check before publishing
- The WhatsApp/phone number is set up as an Indian number (+91). Confirm that's correct.
- Replace the five "Project Title 0X" placeholders with your real project names and links.
