# Demo Information

<!-- Edit the fields below, then run scripts/build_demos.py (or keep --watch running).
     Description supports **bold** text. Other text fields are plain text.
     Source Repository accepts an HTTP(S) URL.
     Video paths are relative to this info.md. Table row order controls slide order.
     Add or remove video rows when changing the group. -->

## Name
04 Viscous Honey Pouring

## Description
This demo shows a Franka Panda tilting a honey-filled pouring vessel above a dish in a coffee-bar scene. Recorded robot poses provide the vessel motion. Newton's implicit MPM solver computes the downstream motion and contact of viscous material, with a metered-outlet option that explicitly specifies when and how material enters the stream. The supplied presentation replays cached motion and liquid surfaces in Blender Cycles, including reconstructed inlet-side liquid and film for a continuous visible surface. Users can change material parameters, regenerate simulation data, or adjust the scene and camera for rendering. The scripts report deposition and spill diagnostics without defining a task-level success score.

## Software Version
Newton 1.7; NVIDIA Isaac Sim 5.1 for robot-motion recording; Blender 4.5 LTS for final rendering. Warp / Python patch versions were not recorded.

## Source Repository
https://github.com/real2worlds2real/scene_demos

## Author
| Name | Homepage | Email |
| --- | --- | --- |
| Shutian Zheng | | |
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
