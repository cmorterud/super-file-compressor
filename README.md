# Super File Compressor (file splitter)

A single static web page that splits a big file into smaller pieces so it can be
uploaded somewhere with a size limit, and joins the pieces back together. It runs
entirely in the browser (works in iPhone Safari). Nothing is uploaded anywhere.

## Use it

1. Open the page (GitHub Pages link: `https://cmorterud.github.io/super-file-compressor/`).
2. **Split** tab: pick the file, choose a piece size (default 20 MB), tap **Split file**.
3. Each piece (`myfile.part001`, `myfile.part002`, …) gets a **Share / Save** button
   (iPhone share sheet: Save to Files, AirDrop, etc.) and a **Download** link.
4. Upload the pieces one at a time.

Optional: tick **Compress with gzip first** to gzip the whole file before splitting.
Pieces are then named `myfile.gz.part001`, ….

## Rejoin the pieces

On the page: **Join** tab, select all pieces, tap **Join pieces**.

On Mac or Linux, in the folder with the pieces:

```sh
cat myfile.part* > myfile
```

If you used gzip:

```sh
cat myfile.gz.part* > myfile.gz && gunzip myfile.gz
```

On Windows (Command Prompt):

```bat
copy /b myfile.part001 + myfile.part002 + myfile.part003 myfile
```

The pieces are plain byte ranges of the original, so the joined file is identical
to the original.

## Deploy (one-time setup)

The workflow in `.github/workflows/pages.yml` publishes `index.html` on every push to `main`.
Before the first run, turn Pages on: repo **Settings → Pages → Build and deployment →
Source: GitHub Actions**. Then re-run the workflow (Actions tab → Deploy to GitHub Pages →
Run workflow).

GitHub Pages on a private repo needs a paid plan. If the repo is private on a free
account, either make it public or just open `index.html` directly.
