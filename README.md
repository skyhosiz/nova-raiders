# NOVA RAIDERS

NOVA RAIDERS is an on-rails sci-fi shooter prototype by **Wasan Chaichumporn / FlukeWorks**. Pilot a spacecraft along a scripted flight path, aim at enemy waves, and score points by destroying enemy ships.

## Play Online

**[Play NOVA RAIDERS on itch.io](https://flukeworks.itch.io/nova-raiders)**

Choose **Run Starfighter Mission** to launch the browser build.

## Gameplay Mechanics

Unity Timeline moves the player rig along a fixed route and cues enemy waves. The ship moves horizontally and vertically within that rig. Its movement is clamped on both axes, and its pitch and roll ease toward the direction of input.

### Player Controls

| Action | Binding |
| --- | --- |
| Move the ship | W, A, S, D |
| Aim | Mouse movement |
| Fire lasers | Hold the left mouse button |

### Enemy System

Enemy prefabs have configurable hit points and point values. Each laser particle collision callback reduces the enemy's health by one. At zero health, the enemy awards points, spawns a destruction effect, and is removed.

### Weapon System

The weapon hides the system cursor and positions a UI crosshair at the mouse. It projects the mouse position into world space through the main camera and turns the ship's laser emitters toward that point. Holding fire enables particle emission.

### Collision Detection

Enemy damage uses particle collision callbacks. The player uses a 3D trigger callback to spawn a destruction effect, remove the ship, and schedule a level restart.

### Score Management

The scoreboard stores an integer for the current run and updates a TextMesh Pro label whenever an enemy awards points. Reloading the scene resets the score.

### Scene Management

`MainLevel` is the sole enabled build scene. After a crash, a coroutine waits one second and reloads the active scene by its build index.

### Dialogue System

Timeline signals advance through serialized dialogue lines and update the on-screen TextMesh Pro label. Timeline also coordinates voice clips and portrait cues with the mission.

### Audio and Visual Effects

The scene plays looping background music. The music object persists across reloads and removes duplicate instances. Laser fire, enemy destruction, and player destruction use particle effects.

## Technology Stack

The local project uses **Unity 6 (6000.0.10f1)**, **C#**, **Universal Render Pipeline 17.0.3**, **Input System 1.8.2**, **Timeline 1.8.7**, and **TextMesh Pro**.

## Source Code Structure

The responsibilities below describe the reviewed local `Assets/Scripts/` directory. The portfolio documents these scripts and excludes their source files.

| Local script | Responsibility |
| --- | --- |
| `PlayerMovement.cs` | Reads movement input and controls local translation, pitch, and roll. |
| `PlayerWeapon.cs` | Updates the crosshair, world-space aim point, and laser emission. |
| `Enemy.cs` | Tracks health, awards points, and spawns destruction effects. |
| `CollisionHandler.cs` | Handles the player's trigger collision and destruction. |
| `GameScenceManager.cs` | Schedules the scene reload after a crash. |
| `ScoreBoard.cs` | Accumulates points and refreshes the score label. |
| `DialogueLines.cs` | Advances the displayed dialogue on Timeline signals. |
| `MusicPlayer.cs` | Keeps one background music object across scene reloads. |

## WebGL Publishing

The local WebGL profile uses the default Unity template, enables data caching, and disables threads. The hosted WebGL build is available on itch.io. A fresh Unity Editor import and WebGL rebuild remain unverified.

## Development Approach

The project builds on the Galaxy Strike course sample. The local scene combines a scripted flight path, enemy wave prefabs, combat, HUD, dialogue, and music into a single browser-published mission.

## Credits and Acknowledgements

- **Wasan Chaichumporn / FlukeWorks** developed and published NOVA RAIDERS. [FlukeWorks on itch.io](https://flukeworks.itch.io/)
- **GameDev.tv** provided the Galaxy Strike learning project, which is the basis for the gameplay scripts and supplies ship and character models, particle sprites, music, and voice clips. [Unity 6 course](https://gamedev.tv/courses/unity6-complete-3d) · [Galaxy Strike sample](https://gitlab.com/GameDevTV/CompleteUnity3D/v4/course/galaxy-strike)
- The local project includes **Starfield Skybox** by Pulsar Bytes and **Terrain Sample Asset Pack** by Unity Technologies. [Starfield Skybox](https://assetstore.unity.com/packages/2d/textures-materials/sky/starfield-skybox-92717) · [Terrain Sample Asset Pack](https://assetstore.unity.com/packages/3d/environments/landscapes/terrain-asset-pack-terrain-sample-145808)
- Other imports include tree packs, TextMesh Pro resources, and the bundled Liberation Sans font.

## Repository Scope

This repository contains the portfolio write-up and a Git ignore file. Course-derived scripts and their Unity metadata, scenes, prefabs, Timelines, project settings, assets, and generated files remain local. The listed credits identify source material. No software license is provided here.

## Known Limitations

The prototype has one scripted mission and a score that resets on reload. A clean clone provides the documentation. Playing the game requires the hosted build, and rebuilding the game requires the original Unity project and its dependencies.
