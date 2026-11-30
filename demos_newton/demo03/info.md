# Demo Information

<!-- Edit the fields below, then run scripts/build_demos.py (or keep --watch running).
     Description supports **bold** text. Other text fields are plain text.
     Source Repository accepts an HTTP(S) URL.
     Video paths are relative to this info.md. Table row order controls slide order.
     Add or remove video rows when changing the group. -->

## Name
03

## Description
The demos are drawn from a long-horizon tactile benchmark project and include two long-horizon tasks and four short-horizon tasks. The project uses TacSL to simulate ultra-thin tactile skins, with cuRobo handling motion planning and control.

### Long-Horizon Tasks

Cutting a Banana and Placing It in a Bowl

The task has two stages: first, pick up a knife and cut the banana into four pieces; then, take a bowl out of a box and place the banana pieces in it. The banana is simulated using Newton’s official MPM method, while rigid objects such as the knife and box are simulated in MuJoCo.

A key challenge is tool use under tactile feedback. We optimized the cutting contact so that the banana can be severed once the blade reaches a sufficient depth, regardless of where along the banana it enters. This improves on approaches based on fixed rigid-body connections. When grasping irregularly shaped banana pieces, tactile signals help the gripper adjust its pose for more accurate grasping. Another challenge is retrieving the bowl during data synthesis when it cannot be directly observed by the scene camera.

Opening a Pot, Stirring Porridge, and Serving It

The task involves opening the pot lid, stirring the porridge, and serving it into a bowl in five spoonfuls. The first four spoonfuls are full. The amount in the fifth spoonful is adjusted to a randomized target, ranging from one-quarter to three-quarters of a full spoonful. The task focuses on detecting whether any porridge spills during transport.

The porridge and liquid are simulated using MPM. We optimized the fluid mesh to improve interactions between the porridge surface and the spoon, resulting in smoother and more realistic motion. We also increased the viscous resistance of the porridge, allowing the task to evaluate stirring performance.

### Short-Horizon Tasks

Gently Grasping a Paper Cup

The paper cup is simulated using MuJoCo and VBD shell. The system uses the compression ratio to estimate deformation and prevent the cup from being crushed during grasping. Grasp poses are also randomized during data synthesis.

Wiping a Bowl

A VBD sponge is bidirectionally coupled with MuJoCo. Stains fade according to local pressure thresholds and contact dose. After wiping, the system observes the result and selects whether to retry at a different location.

Pouring Tea

The pouring task is simulated using MuJoCo and Warp PBF. The stream shape is controlled based on the tea pot’s mechanical properties and geometry. Pouring stops when the target amount of particles has entered the cup, while the poses of the pot and cup are perturbed.

Opening a Box

The box is simulated in MuJoCo, with the lid modeled as a rigid body attached by a passive hinge. A contact point is defined at the opening. The robot first uses tactile feedback to probe the box edge, then opens a small gap and adjusts its pose to maintain stable contact.

## Software Version
Newton 1.6.1, Isaac Lab 3.0+, Isaac Sim 6.1

## Source Repository
<!-- Add the source repository URL. -->

## Author
| Name | Homepage | Email |
| --- | --- | --- |
| Qiwei Wu | https://nathanwu7.github.io | |
| Fangyuan Shi | | fangyuanshi2006@gmail.com |
| Baijun Chen | https://byml-c.github.io | |

## Author Homepage
<!-- Add a personal homepage URL. Used as the author's name link when provided. -->

## Author Email
<!-- Add an email address. Used as the author's name link when no homepage is provided. -->

## Videos
| Name | Path |
| --- | --- |
| 01 | 01.mp4 |
| 02 | 02.mp4 |
| 03 | 03.mp4 |
| 04 | 04.mp4 |
| 05 | 05.mp4 |
| 06 | 06.mp4 |
