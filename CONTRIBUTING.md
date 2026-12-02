# Contributing Demos

Contribute a demo through either an Issue or a pull request. Both methods use video files and the same English `info.md` format. Maintainers Xiang Xiao and Lu Shi review submissions before adding them to the published gallery.

## Choose a contribution method

| Method | What you do | What happens next |
| --- | --- | --- |
| [Issue](#submit-an-issue) | Upload videos and `info.md`, or paste the metadata, in a demo submission Issue. No fork or Git commands are needed. | Maintainers review the materials and prepare a pull request containing the approved files. |
| [Pull request](#submit-a-pull-request) | Add videos and `info.md` to a branch and open a pull request. | CI checks the files; maintainers review and merge the approved submission. |

Both methods lead to a reviewed pull request. Once that pull request is merged into `main`, CI/CD generates and publishes the gallery pages automatically.

## What to submit

- One or more video files. MP4 is preferred; check that each video plays in a browser.
- An `info.md` containing the demo title, description, software versions, source repository, authors, and video list.

Use `demos_newton/` for Newton demos and `demos_physx/` for PhysX / Isaac demos. Each demo group has one folder. Videos in the same group share the description, software versions, repository, and authors, and appear in a carousel on the website.

For a new group submitted by pull request, use the next unused `demoNN` folder number, with two digits. Maintainers may adjust the number if submissions overlap. For an update to an existing group, edit that group's folder and `info.md`. Issue contributors can leave a new folder number undecided; maintainers assign it when preparing the files.

Example submission:

```text
demos_newton/
└── demoNN/
    ├── info.md
    ├── 01.mp4
    └── 02.mp4
```

## Metadata template

Copy this template into your group's `info.md` and replace the example values. Keep all headings and table column names unchanged. Use English for the displayed text and list the software versions actually used. Leave unknown or inapplicable fields blank instead of guessing.

```markdown
# Demo Information

## Name
NN Demo Title

## Description
Describe what the video shows, the task being demonstrated, and how the simulation works.

## Software Version
Simulator name and version; other relevant software and versions.

## Source Repository
https://github.com/your-account/your-repository

## Author
Your Name

## Author Homepage
https://your-homepage.example

## Author Email
your-name@example.com

## Videos
| Name | Path |
| --- | --- |
| Front view | 01.mp4 |
| Side view | 02.mp4 |
```

The `Name` field becomes the group title. Video paths are relative to `info.md`, must stay inside the group folder, and must match the submitted filenames. The table controls the displayed videos and their order. Add a row for each video you want displayed and remove the example rows you do not use.

Author names link to their homepages when supplied, or to their email addresses when no homepage is provided. Contact fields are optional. For multiple authors, replace the single name under `Author` with this table; the separate `Author Homepage` and `Author Email` sections can remain blank:

```markdown
## Author
| Name | Homepage | Email |
| --- | --- | --- |
| First Author | https://first-author.example | |
| Second Author | | second-author@example.com |
```

Descriptions support `**bold text**`, `### Subsection headings`, and paragraphs separated by blank lines. See [Demo Authoring](documents/demo-authoring.md) for the full format reference.

## Submit an Issue

1. Open a [demo submission Issue](https://github.com/XiangXiao128/NewtonRepoCollection/issues/new?template=demo_submission.yml). Use one Issue per demo group.
2. Select Newton or PhysX / Isaac, provide the demo title, and indicate whether the submission is a new group or an update. For an update, identify the existing folder.
3. Drag the video files into the Videos field, or provide download links accessible to maintainers if attachment upload is unavailable.
4. Attach the completed `info.md` in the Metadata field, or paste its full contents inside a fenced Markdown code block. Use the [metadata template](#metadata-template) above and make the video filenames in its table match the supplied files.
5. Submit the Issue and respond to maintainer feedback. Add revisions, replacement files, and additional information as comments on the same Issue.

You do not need to fork the repository, create a branch, or submit HTML for this method. Issue attachments and comments do not automatically become repository files or trigger a website deployment. After approving the materials, a maintainer prepares a linked pull request so that the files go through the same CI and merge process as other demos.

## Submit a pull request

1. Fork this repository and create a branch for your submission. Collaborators with repository access can use a branch in this repository.
2. Add your videos and completed `info.md` to the appropriate demo folder.
3. Commit those files, push your branch, and open a pull request targeting `main`.
4. Complete the pull request template: identify the platform and demo folder, summarize the demo, and say whether it is a new group or an update. Mention any unavailable metadata or source code. Link the original Issue if there is one.
5. Wait for maintainer review and respond to any requested changes.

Submit demo files and metadata only. The CI check validates the submission and builds the galleries without publishing them. Keep website styling, JavaScript, and unrelated demos out of a content submission.

An optional local preview is available with Python 3.9 or newer:

```sh
python3 scripts/build_demos.py
```

Then open `documents/demos_newton.html` or `documents/demos_physx.html` in a browser. You do not need to include the locally generated HTML in your submission.

## Maintainer review and publication

1. Review the Issue or pull request for the appropriate gallery, clear descriptions, accurate software versions, working repository and author links, and the intended video order. Request revisions as needed.
2. For an approved Issue submission, download the submitted videos, copy the attached or pasted metadata into `info.md`, and add the files to a new branch in the appropriate demo folder. Preserve the submitted author information. Open a pull request referencing the Issue; use `Closes #<issue-number>` in its description when that PR will complete the submission. Direct pull request submissions already contain the repository files and can proceed to the next step.
3. Wait for the **Check and build galleries** check to pass. It runs the tests, checks JavaScript syntax, requires `info.md` for video groups, validates metadata and video paths, and builds both pages. Missing metadata and invalid paths must be corrected before merging.
4. Preview locally when needed with `python3 scripts/build_demos.py`, then inspect playback, navigation, text layout, and links. Update the README group/video counts if the submission changes them.
5. Merge the pull request into `main` after the required approving review and CI checks pass. Approving or closing an Issue, or approving a pull request without merging it, does not deploy anything.
6. The **Demo site CI/CD** workflow rechecks the merged source, generates the HTML, packages the pages and videos, and publishes them to GitHub Pages. Check its **Publish GitHub Pages** job and both published galleries after deployment, then update the submission Issue with the result if needed.

Neither contributors nor maintainers need to commit regenerated HTML for publication. The workflow publishes freshly generated files directly, without writing them back to the branch. Run the build command locally whenever you need to refresh the checked-in HTML for a local preview.

## One-time repository setup

Maintainers must enable the following settings after committing the workflow:

1. In **Settings → Pages → Build and deployment → Source**, select **GitHub Actions**. The galleries are published at `documents/demos_newton.html` and `documents/demos_physx.html`. See [GitHub's Pages workflow guide](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).
2. Add a branch protection rule or ruleset for `main` that requires a pull request, at least one approving review, and the **Check and build galleries** status check before merging. Select that check after the workflow has run once. See [GitHub's branch protection guide](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).

The workflow publishes any push to `main`; branch protection is what enforces the review requirement. Use reviewed pull requests for gallery updates and avoid bypassing those rules.

The workflow can also be run manually from **Actions → Demo site CI/CD → Run workflow**. Select `main` to rebuild and republish its current content; manual runs on other branches only validate and build. This is useful for retrying a deployment after fixing Pages settings or a temporary deployment failure.

Issues and unmerged pull requests do not publish demos. The workflow uses GitHub's built-in token and does not require an extra repository secret. Website generation and tests run in CI; browser-loaded visitor statistics remain separate third-party services.
