# Demo Information

<!-- Edit the fields below, then run scripts/build_demos.py (or keep --watch running).
     Description supports **bold** text. Other text fields are plain text.
     Source Repository accepts an HTTP(S) URL.
     Video paths are relative to this info.md. Table row order controls slide order.
     Add or remove video rows when changing the group. -->

## Name
05 Robotic Rope Shaping

## Description
A Franka robot reshapes a rope into a target letter through repeated pick-and-place actions on a table in a furnished living room. The rope is represented by 27 rigid capsule links connected by constrained joints, with CPU PhysX computing gravity, contact, friction, and chain motion in Isaac Sim 5.1. A scripted planner searches candidate grasp points and destinations using a simplified chain-drag model, then replans from the observed rope after each action. The robot executes these actions through differential inverse kinematics. Success requires the released rope to settle near the tabletop and match the target shape within a defined geometric tolerance. The scripts support camera changes, different letters, and controlled initial-state variation.

## Software Version
NVIDIA Isaac Sim 5.1 (standalone); bundled PhysX. Exact patch / SDK versions were not recorded.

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
