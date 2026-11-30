# Demo Information

<!-- Edit the fields below, then run scripts/build_demos.py (or keep --watch running).
     Description supports **bold** text. Other text fields are plain text.
     Source Repository accepts an HTTP(S) URL.
     Video paths are relative to this info.md. Table row order controls slide order.
     Add or remove video rows when changing the group. -->

## Name
04 Robotic Sand Shaping

## Description
A Franka robot fitted with a flat scraper shapes a sand bed on a desk in a furnished study. The native task moves granular material along straight strokes to carve a target letter, then inspects the remaining sand and can repair incomplete strokes. Isaac Sim 5.1 supplies the robot, scene, and rendering, while PhysX PBD simulates the sand particles with GPU dynamics. Task completion is measured from the observed sand-height map against the target shape. The package also includes a separate, two-stroke presentation replay: it reconstructs a continuous sand surface from saved particle-density data and replays recorded robot motion, allowing camera changes without rerunning the granular simulation.

## Software Version
NVIDIA Isaac Sim 5.1 (standalone); bundled PhysX. Presentation replay uses a 24 fps timeline.

## Source Repository
https://github.com/real2worlds2real/scene_demos

## Author
| Name | Homepage | Email |
| --- | --- | --- |
| Haoran Lu | | |
| Jinzhong Gu | | |
| Jiakai Chen | https://jiaka1chen.github.io/ |  |
| Xinyi Cao | | |
| Yan Shen | https://sxy7147.github.io/ |  |
| Hangke Sui | https://suihangke.github.io/ |  |
| Ruihai Wu | https://warshallrho.github.io/ |  |

## Author Homepage
<!-- Add a personal homepage URL. Used as the author's name link when provided. -->

## Author Email
<!-- Add an email address. Used as the author's name link when no homepage is provided. -->

## Videos
| Name | Path |
| --- | --- |
| 01 | 01.mp4 |
