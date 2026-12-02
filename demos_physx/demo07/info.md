# Demo Information

<!-- Edit the fields below, then run scripts/build_demos.py (or keep --watch running).
     Description supports **bold** text. Other text fields are plain text.
     Source Repository accepts an HTTP(S) URL.
     Video paths are relative to this info.md. Table row order controls slide order.
     Add or remove video rows when changing the group. -->

## Name
07 Record-Player Cover Operation

## Description
This demo shows a Franka Panda opening and closing a record player's dust cover in a listening-booth scene. A native CPU PhysX simulation models the hinged cover, motor-driven platter, and robot. After approaching the handle, the robot uses a releasable fixed grasp constraint to lift the cover, holds it open while the platter runs near 33⅓ RPM, then closes it, releases, and retreats. Automated checks evaluate opening and closing angles, hinge stability, target tracking, platter speed, and grasp alignment. Blender Cycles renders the supplied motion cache with slowed playback. A separate hinge-only mode tests the mechanism without the robot grasp constraint.

## Software Version
NVIDIA Isaac Sim 5.1; Blender 4.5 LTS for final rendering. Exact patch / PhysX SDK versions were not recorded.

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
