# Strike House VR

A ten-pin bowling game for the Meta Quest 3, set in a six-lane neon alley. Bowl on your own or challenge Alex, the alley regular, to a match.

Built in Unreal Engine 5.7, entirely in Blueprints.

![Strike House VR gameplay](.github/preview.webp)

[Download the full trailer](https://github.com/SR7D3V/StrikeHouseVR/releases/download/v1.0.0/StrikeHouseVR-Trailer.mp4) (2 minutes, with sound)

## Features

- Physics-based balls and pins. Swing your arm to throw, and roll your wrist to hook the ball.
- Full ten-pin scoring, shown on the monitor above your lane and on a scoreboard on your wrist.
- Head-to-head matches against Alex, with four difficulty levels.
- Left- and right-handed play.
- Optional bumpers.

## Controls

These are for right-handed play. If you switch to left-handed in Settings, the controls swap hands.

| Action | Control |
|---|---|
| Pick up a ball | Hold the right grip |
| Throw | Swing and let go of the grip |
| Teleport | Push the right stick forward, aim, release |
| Turn | Left stick, left or right |
| Select | Point with your right hand and pull the trigger |
| Check the score | Look at the back of your left hand |
| Settings | **Y** or **B** |

To play against Alex, walk up to him, select **Talk to Alex**, then **Challenge**.

## Playing it on your Quest

1. Download the APK from the [latest release](https://github.com/SR7D3V/StrikeHouseVR/releases/latest).
2. Turn on [Developer Mode](https://developers.meta.com/horizon/documentation/android-apps/enable-developer-mode) for your headset and connect it to your computer over USB.
3. Install the APK with [Meta Quest Developer Hub](https://developers.meta.com/horizon/documentation/unreal/ts-mqdh-getting-started/), or run `adb install` followed by the file name.
4. In the headset, open your Library and look under **Unknown Sources**.

## Running the project

You'll need Unreal Engine 5.7. No C++ compiler is required.

1. Clone the repo, or download and unzip it.
2. Open `StrikeHouseVR.uproject`. The first launch takes a few minutes while shaders compile.
3. Connect your headset with Quest Link and choose **VR Preview** from the Play menu.

### Building it for the headset

You'll need Unreal's Android tools. Install them from **Platforms > SDK Management > Android**, or follow Epic's [Android Quick Start](https://dev.epicgames.com/documentation/unreal-engine/android-quick-start).

Then turn on Developer Mode for your Quest, connect it over USB, and select it under **Platforms > Quick Launch**. The project is already set up for Quest 3.

### No sound over Quest Link?

Set your PC's audio output to the headset before opening Unreal, then restart the editor if it was already running.

## Credits

Alex is based on a character by [Quaternius](https://quaternius.com). Some furniture and textures come from [Poly Haven](https://polyhaven.com), and the bowling sounds are recordings from [Freesound](https://freesound.org). The full list is in [CREDITS.md](CREDITS.md).

## Team

- Navya Thomas
- Swarnim Rai
