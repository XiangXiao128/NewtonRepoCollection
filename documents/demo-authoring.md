# Demo Authoring

For contributor submissions, start with [Contributing](../CONTRIBUTING.md). Contributors can upload videos and an English `info.md` through an Issue, or submit the files directly in a pull request. Maintainers organize approved Issue materials into a linked pull request. After review and merge, CI/CD generates and publishes the pages. This document provides the detailed metadata and local preview reference.

Each direct subfolder of `demos_physx` or `demos_newton` is one demo group. Its videos appear in one horizontal carousel, with shared information on the right. On narrow screens, the information appears below the carousel. Swipe, scroll horizontally, use the arrow buttons, or focus the carousel and press the left/right arrow keys to change videos.

PhysX videos and metadata live in `demos_physx/`, and its gallery is generated at `documents/demos_physx.html`. Use this page URL for PhysX demos; the previous Isaac gallery URL is no longer published.

The currently displayed video autoplays muted and loops. Moving to another slide starts that video automatically and pauses the others in the group. Player controls remain available, including sound. Autoplay follows browser settings.

The page expands to a maximum width of 1600 px. Each desktop demo has a 600 px video and information area; on narrow screens, the information area is 460 px high below the video. Software Version has three lines of content height; Source Repository and Author each have two. Description uses the remaining height. Long text scrolls vertically inside its own content area, keeping the video and group layout stable.

Both galleries share `documents/assets/demos.css`. The primary accent is NVIDIA Green (`#76B900`), with darker green links for readability.

## Edit group information

Every group contains an `info.md` with the same English headings. Fill in text below the headings, outside the HTML comments. Keep the headings and video table column names unchanged. Description supports inline bold text using `**text**`, for example `**MujocoSolver and VBD**`, and subsection headings using `### Heading`. Blank lines preserve paragraph separation. Other text fields use plain text, and Source Repository accepts a complete HTTP or HTTPS URL. Empty text fields remain blank on the page.

For example:

```markdown
# Demo Information

## Name
Robot Manipulation

## Description
A robot picks up and places objects.

## Software Version
Simulator 1.0

## Source Repository
https://example.com/source

## Author
Author Name

## Author Homepage
https://example.com

## Author Email
author@example.com

## Videos
| Name | Path |
| --- | --- |
| Front view | 01.mp4 |
| Side view | 02.mp4 |
```

`Name` is the displayed group title. Each video row supplies its displayed name and a file path relative to that group's `info.md`. Rows determine slide order. Paths can contain spaces and must point to files inside the group folder. Supported extensions are `.mp4`, `.webm`, `.mov`, and `.m4v`; actual playback depends on the browser and video codec. Use plain cell text without `|` characters.

`Author Homepage` and `Author Email` are optional contact fields. The displayed author name links to the homepage when supplied, or to a `mailto:` link when only an email is supplied. A homepage without a scheme uses HTTPS. If both contact fields are blank, the name stays plain text. These fields do not add rows to the page: the layout still has Description, Software Version, Source Repository, and Author. Older metadata files without the contact headings are also supported.

For multiple authors, use a table under `Author` instead of a single name:

```markdown
## Author
| Name | Homepage | Email |
| --- | --- | --- |
| First Author | https://example.com | |
| Second Author | | author@example.com |
```

Each name gets its own link. Leave unused contact cells blank. In this format, the table supplies each author's contact information; the separate `Author Homepage` and `Author Email` sections can stay blank. The names appear together in the existing Author row, in table order.

## Synchronize the HTML pages

Run from the repository root:

```sh
python3 scripts/build_demos.py
```

The script reads every group's `info.md` and regenerates `documents/demos_physx.html` and `documents/demos_newton.html`. It preserves existing `info.md` files. If a required heading or video path is invalid, it reports the affected file and leaves the existing HTML pages unchanged.

For automatic rebuilding while editing:

```sh
python3 scripts/build_demos.py --watch
```

Keep the command running, save your edits, and refresh the browser. Stop it with Ctrl+C. Watching updates the HTML files on disk; it does not reload an open browser tab. No background service is installed.

Both generated pages work when opened directly in a browser. Keep `documents/assets` and the demo video directories in their relative locations. If publishing the site, publish the rebuilt HTML, assets, and videos together.

CI runs `python3 scripts/build_demos.py --check` before building. This mode requires an existing `info.md` for each group containing videos and validates the metadata and referenced video files without creating templates or changing HTML. For online publication, the GitHub Actions workflow rebuilds and deploys the merged source on `main`; generated HTML does not need to be committed. Local preview generation remains manual or watcher-driven. The one-time Pages and review-rule setup is documented in [Contributing](../CONTRIBUTING.md#one-time-repository-setup).

## Add videos or groups

For an existing group, copy the video into its folder and add its Name / Path row to `info.md`. Remove rows when removing videos, and update paths when renaming files. The explicit table controls which videos are displayed.

For a new group, create a subfolder under `demos_physx` or `demos_newton`, add videos, and run the build command. A new English `info.md` is initialized from the files in that folder, then included in the gallery. Fill in the new template and rebuild. Existing metadata is never overwritten. Group order follows folder names.

## Visitor statistics

Both pages record site pageviews through [Busuanzi](https://busuanzi.ibruce.info/). The `Total site views` element is hidden by the shared CSS, while its original script and element IDs remain in place so counting continues. The CSS uses `display: none !important` because the provider sets inline display styles. The service loads only on `xiangxiao128.github.io/NewtonRepoCollection/`; local previews make no counter requests. The number is the provider's cumulative site pageview count, not a count of unique people or IP addresses. Busuanzi groups site totals by hostname, so other pages on that hostname that use the same service can contribute. Counts start when tracking is installed and cannot recover past visits. Service failures also stay hidden. Publish the regenerated HTML and shared JavaScript/CSS together.

To inspect the hidden total, open the browser developer console on a published gallery and evaluate `document.getElementById('busuanzi_value_site_pv').textContent`. It returns the last loaded total, or `Unavailable` if the request failed or timed out. Hiding the element does not reset the provider's stored count.

The footer also embeds the shared [MapMyVisitors](https://mapmyvisitors.com/) visitor map using the supplied widget key, with the centered heading "Website Visitors Around the World" above it. Both pages use the same map. Its script loads over HTTPS only on the published site; local previews show an availability message. To replace the map, update `data-map-src` in the page template in `scripts/build_demos.py` and rebuild. IP-derived locations are approximate. MapMyVisitors and Busuanzi are separate services, so their visitor and view totals may differ.

The PhysX page rename keeps the same hostname, Busuanzi site counter, and MapMyVisitors widget key. Existing site totals are retained, and visits to the new page continue to accumulate through the same services. Reports grouped by page URL may list the new gallery path separately from the old one. Removing the old page does not reset the services' stored statistics or change the map's reporting period.

The map uses a pale gray-white background (`co=f5f7f2`), light green land (`cl=c9ddb2`), and dark gray-green text (`ct=3f5134`). These query parameters control the map palette independently of the page's CSS. The provider's visitor markers retain their original colors.

The map's Pageviews and date labels and the Busuanzi total are hidden by the shared CSS; the map remains visible. Hiding these labels does not change the map's reporting period. The provider documents the public widget as showing recent visits, independently of the date range selected on its statistics page; it must not be described as a permanent archive of all visitor locations.

## Verification

```sh
python3 -m unittest discover -s tests -v
node --check documents/assets/demos.js
```

Python tests cover initialization, metadata and video-order synchronization, invalid paths, and automatic rebuilding. Node is needed only for the optional JavaScript syntax check.
