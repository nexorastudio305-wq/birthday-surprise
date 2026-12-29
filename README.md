# Birthday Surprise Website

A small birthday surprise website for GitHub Pages.

## Files
- `index.html` — the website.
- `audio/` — put your own MP3 here and name it `surprise.mp3`.

## Add your sound
1. Choose an MP3 that you have permission to use.
2. Put it inside the `audio` folder.
3. Rename the file exactly to `surprise.mp3`.
4. Keep the path as `audio/surprise.mp3`.
5. Upload the website files and the audio folder to your GitHub repository.

The sound starts only after the visitor taps **Open present**, because browsers generally block audio autoplay before a user interaction. It loops until the visitor presses **Stop sound** or closes the page.

## Publish with GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html`, `README.md`, and the `audio` folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then save.
6. Open the Pages URL GitHub gives you.

The birthday field is an entry screen only; it does not check a pre-set birthday. You can customize the text in `index.html`.
