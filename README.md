# CadBid Bug Report

Open `index.html` in a browser to view the bug report.

## GitHub Pages

Upload all files in this folder to a GitHub repository:

```text
index.html
README.md
.nojekyll
evidence/
```

Then enable GitHub Pages from repository settings:

```text
Settings > Pages > Deploy from a branch > main > /root > Save
```

The report will open directly from the GitHub Pages link.

How to add evidence:

1. Put screenshots and videos inside the `evidence` folder.
2. Use simple names such as `BUG-002_video.mp4` or `BUG-002_screenshot.png`.
3. Add or edit the matching bug object in `index.html`.
4. Send the full `cadbid_bug_report` folder as a zip file.

Important: the videos are embedded as local file references. They are not stored inside the HTML file itself, so the `evidence` folder must stay beside `index.html`.
