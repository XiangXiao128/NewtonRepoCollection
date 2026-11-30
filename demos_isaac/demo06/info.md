# Demo Information

<!-- Edit the fields below, then run scripts/build_demos.py (or keep --watch running).
     Description supports **bold** text. Other text fields are plain text.
     Source Repository accepts an HTTP(S) URL.
     Video paths are relative to this info.md. Table row order controls slide order.
     Add or remove video rows when changing the group. -->

## Name
06 Cup Lifting and Impact Fracture

## Description
This demo presents a Franka Panda lifting and releasing a porcelain cup in a ceramics studio. The full robot sequence is replayed from supplied motion data. A separate native PhysX simulation computes the cup's free fall and impact: a contact-impulse threshold switches the intact body to 36 precomputed closed fragments, preserving the pre-impact rigid-body motion before simulating their collisions and settling. Validation checks cover finite states, fragment separation, residual speed, floor penetration, momentum handoff, and excessive energy growth. Blender Cycles renders the cached result with a slowed physics playback. The model demonstrates impact-triggered prefracture rather than crack propagation or calibrated ceramic failure.

## Software Version
NVIDIA Isaac Sim 5.1; Isaac Lab 2.3; Blender 4.5 LTS. Exact patch / PhysX SDK versions were not recorded.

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
