# Pablo Cabrera Website

A responsive, YouTube-inspired personal landing page for GitHub Pages.

## YouTube video integration

### Automatic latest uploads
The Latest uploads section embeds the channel's uploads playlist. The channel ID configured in `index.html` is `UCfnC323wB8x28vj1uFvhMdg`; the corresponding uploads playlist ID is `UUfnC323wB8x28vj1uFvhMdg` (the first two characters change from `UC` to `UU`). New public uploads should appear in the embedded playlist automatically. This method does not require a YouTube Data API key.

### Manually featured videos
Open `index.html` and find `const FEATURED_VIDEOS` near the bottom. Add up to three entries:

```js
const FEATURED_VIDEOS = [
  {
    title: 'My RV storage guide',
    id: 'YOUR_VIDEO_ID',
    description: 'A practical guide to choosing RV storage.'
  },
  {
    title: 'My latest project',
    id: 'ANOTHER_VIDEO_ID',
    description: 'A walkthrough of a project I built.'
  }
];
```

The video ID is the part after `v=` in a YouTube watch URL. For a Shorts URL such as `https://www.youtube.com/shorts/VIDEO_ID`, use the part after `/shorts/`. Save the file and push the change to GitHub to publish it.

## Publish with GitHub Pages

1. Create a repository named `pablo-cabrera-site` under `pablocabrera67` (or use your existing website repository).
2. Upload `index.html` and this `README.md` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will provide the published Pages URL.

## Links
- YouTube: https://www.youtube.com/@pablocabrera-l6k
- GitHub: https://github.com/pablocabrera67
- RV Trip Planner: https://pablocabrera67.github.io/rv-trip-planner/
