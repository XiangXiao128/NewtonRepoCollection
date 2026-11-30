# Demo Information

<!-- Edit the fields below, then run scripts/build_demos.py (or keep --watch running).
     Description supports **bold** text. Other text fields are plain text.
     Source Repository accepts an HTTP(S) URL.
     Video paths are relative to this info.md. Table row order controls slide order.
     Add or remove video rows when changing the group. -->

## Name
03 Cucumber Cutting and Knife Placement

## Description
A Franka robot retrieves a chef’s knife from a rack, cuts a cucumber on a chopping board, separates the two pieces, and returns the knife to a second rack. The task runs in a furnished kitchen in Isaac Sim 5.1. CPU PhysX simulates the robot, tool contacts, and separated rigid pieces, while custom geometry code slices and caps the cucumber mesh along the blade plane. A Cartesian waypoint controller drives the arm through differential inverse kinematics. Completion is checked from the resulting geometry, knife placement, and hand withdrawal. The supplied scene and scripts support new camera viewpoints and fresh simulation runs, with video and JSON reports as outputs.

## Software Version
NVIDIA Isaac Sim 5.1 (standalone); bundled PhysX. Exact patch / SDK versions were not recorded.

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
