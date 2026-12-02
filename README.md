# NewtonRepoCollection

Watch the demos online:

- [Isaac Demos](https://xiangxiao128.github.io/NewtonRepoCollection/documents/demos_isaac.html): 8 groups, 11 videos.
- [Newton Demos](https://xiangxiao128.github.io/NewtonRepoCollection/documents/demos_newton.html): 4 groups, 10 videos.

Scan the QR code to open Newton Demos:

<a href="https://xiangxiao128.github.io/NewtonRepoCollection/documents/demos_newton.html"><img src="documents/assets/newton-demos-qr.png" alt="QR code for the Newton Demos page" width="240" height="240"></a>

## Contribute a demo

Submit your video files and an English `info.md` in a pull request. CI checks the submission; maintainers review and merge approved demos into `main`; GitHub Actions then generates and publishes the gallery pages. Contributors do not need to submit generated HTML or change the website's CSS or JavaScript.

See [Contributing](CONTRIBUTING.md) for the folder structure, metadata template, submission steps, and maintainer review process.

## Local preview and maintenance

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

## Review and automatic publication

The [Demo site CI/CD workflow](.github/workflows/pages.yml) implements this process:

```text
Contributor submits videos + info.md in a pull request
  → CI validates metadata and paths, runs tests, and builds both galleries
  → Maintainer reviews, approves, and merges into main
  → CI rebuilds the merged content
  → GitHub Actions publishes both galleries and their videos
```

Pull requests do not deploy. Clicking Approve alone does not deploy either; merging into `main` triggers publication. Failed checks stop the deployment. Neither contributors nor maintainers need to generate or commit HTML for online updates. The workflow publishes generated files directly and does not commit them back, so local previews still need the build command or watcher above.

For one-time setup, select **GitHub Actions** as the Pages source, and protect `main` with required pull request reviews and the **Check and build galleries** status check. The workflow publishes any push to `main`; branch rules enforce the review requirement. See [repository setup](CONTRIBUTING.md#one-time-repository-setup) for the exact settings and manual retry instructions. The current gallery URLs stay unchanged.

Local edits and unmerged contributor submissions are not published. See [Contributing](CONTRIBUTING.md#maintainer-review-and-publication) for the review and publication steps.

See [Demo Authoring](documents/demo-authoring.md) for the template and instructions for adding videos or groups. Generated HTML should not be edited directly.
