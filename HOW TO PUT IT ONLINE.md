# Putting the 3D Video Exporter online

The exporter is one file, `index.html`. It needs no server code, so any free static host works. It must be served over **https** (all the options below are), and visitors need **Chrome or Edge on a computer**.

## Option A: GitHub Pages (free, permanent link)

1. Sign in at github.com and click **New repository**. Name it, for example, `3d-video-exporter`, set it to **Public**, and create it.
2. Click **uploading an existing file**, drag in `index.html`, and click **Commit changes**.
3. Go to **Settings → Pages**. Under "Branch", choose `main` and `/ (root)`, then click **Save**.
4. After about a minute, your link appears at the top of that page:
   `https://<your-username>.github.io/3d-video-exporter/`

To update it later, upload the new `index.html` to the same repository.

## Option B: Netlify (free, drag and drop)

1. Sign in at app.netlify.com.
2. Go to **Sites → Add new site → Deploy manually** and drag the whole `exporter` folder onto the page.
3. You get a link like `https://something-random.netlify.app`. Rename it under **Site configuration → Change site name**.

## Test it on your own computer first

Double-clicking `index.html` won't work, because browsers block parts of it on `file://` pages. Run a tiny local server from the project folder instead:

```powershell
python -m http.server 8765 --directory exporter
```

Then open http://localhost:8765 in Chrome and click **Try an example**.
