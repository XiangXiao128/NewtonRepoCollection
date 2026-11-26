# NewtonRepoCollection

Watch the demos online:

- [Isaac Demos](https://xiangxiao128.github.io/NewtonRepoCollection/documents/demos_isaac.html): 7 groups, 10 videos.
- [Newton Demos](https://xiangxiao128.github.io/NewtonRepoCollection/documents/demos_newton.html): 4 groups, 10 videos.

Scan the QR code to open Newton Demos:

<a href="https://xiangxiao128.github.io/NewtonRepoCollection/documents/demos_newton.html"><img src="documents/assets/newton-demos-qr.png" alt="QR code for the Newton Demos page" width="240" height="240"></a>

For local viewing, download the repository and open `documents/demos_isaac.html` or `documents/demos_newton.html` in a browser. The links above open the published GitHub Pages site; opening an HTML file in GitHub's repository view displays its source code.

Each subfolder is one demo group. Swipe horizontally or use Previous / Next to browse its videos. The group shares four information rows: Description, Software Version, Source Repository, and Author.

The current video starts automatically, muted and looping. Switching slides starts the newly displayed video and pauses the other videos in that group. Use the player controls to enable sound if needed.

Edit the English `info.md` in a demo subfolder to update its name, shared information, video names, relative paths, and slide order. From the repository root, synchronize both HTML pages with Python 3.9 or newer (no extra packages required):

```sh
python3 scripts/build_demos.py
```

For automatic synchronization while editing, run the following command from the repository root and keep the terminal running:

```sh
python3 scripts/build_demos.py --watch
```

Edit and save any demo subfolder's `info.md` (for example, `demos_newton/demo03/info.md`). The watcher automatically regenerates both HTML pages. Refresh the corresponding page in your browser to see the latest text; the browser tab does not reload automatically.

Press Ctrl+C to stop watching. Without the watcher running, saved Markdown changes do not update the HTML automatically; run `python3 scripts/build_demos.py` once to synchronize them instead.

To update the online demo pages, commit and push the edited metadata and regenerated HTML to `main`, then wait for the GitHub Pages deployment to finish. Local edits are not published automatically.

See [Demo Authoring](documents/demo-authoring.md) for the template and instructions for adding videos or groups. Generated HTML should not be edited directly.
