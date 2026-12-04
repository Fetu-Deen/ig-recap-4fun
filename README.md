# Instagram Year Recap (unofficial)

Turn your Instagram data export into 12 Story-sized slides (1080×1920) with your likes, DMs, top people and a little roasting.

**Try it:** `https://fetu-deen.github.io/ig-recap/`

> Not made by or connected to Instagram or Meta. Just a vibe-coded recap.

## How to use it

1. **Ask Instagram for your data.** In the app: Profile › ☰ › Accounts Center › Your information and permissions › Export your information › Create export › your profile › Export to device. Set **Format to JSON** (it starts on HTML) and **Media quality to Lower**, then start the export.
2. **Download the ZIP** when Instagram notifies you. Don't unzip it.
3. **Open the site and pick the ZIP.** Your slides show up right away.
4. **Tap any name to black it out**, then make the images and save them to your Photos.

Tip: if you open the link from inside Instagram, switch to Safari or Chrome first so saving works smoothly.

## Privacy

Everything runs in your browser. Your ZIP is read on your own device and never uploaded. There's no server, no tracking, and the page never asks for a password. The code is all in `index.html` if you want to check.

## How it works

- **zip.js** reads only the JSON files it needs straight from the ZIP (photos and videos are skipped).
- **JavaScript** counts your activity for the chosen year: likes, comments, story likes, saves, followers, DMs and your peak hour.
- The slides are built in HTML/CSS, and **html2canvas** turns each one into a PNG.
- It's a single static file hosted on **GitHub Pages**.

The counting logic started as a Python script (`recap.py`) and was ported to JavaScript so it runs client-side. Both give identical numbers on the same export.

## Run it yourself

It's one file with no build step. Clone the repo and serve it locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

To make it yours, edit `CREATOR` and `SITE_URL` at the top of the script in `index.html`.

## Credits

Made by [@fetu_deen](https://www.instagram.com/fetu_deen/). Built with [zip.js](https://github.com/gildas-lormeau/zip.js) and [html2canvas](https://html2canvas.hertzen.com/).
