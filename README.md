# Gift Drops: Telegram gifts you can grab, stretch and throw

On Android, the gifts pinned to a profile become drops of liquid glass. They orbit the avatar, bend what is behind
them and follow your finger. Scroll up, and the camera cutout swallows the avatar.

[![A drop held by a finger, the avatar going into the camera cutout, the drops lit up by music](media/preview.jpg)](media/demo.mp4)

[Watch the demo](media/demo.mp4) (35 seconds, no sound). The profile in it is invented, and its colour
changes only for the video: that is not part of the patch.

## Why

A collectible gift is something people choose, pay for and show off. On an Android profile it is a small bubble that
floats past the avatar. You can look at it, but there is little to do with it.

The experimental profile in Telegram for iOS treats gifts as objects: they have weight, they stretch, they bump into each
other. Gift Drops brings that to Android and fits it to the phone's own camera cutout.

## What it does

### 1. The drops

Pinned gifts circle the avatar on three tilted rings, passing behind it and in front of it.

- Each drop is clear glass: the avatar, the name and the header's emoji pattern bend as it passes over them.
- Drops are seen through each other when one passes over another.
- A drop lights the edge of the avatar and the buttons it comes close to.
- Small stars float inside and lag behind when the drop moves.

### 2. Holding a gift

Touch a drop and it grows under your finger, so you can see the gift up close. Drag it anywhere on the screen: the glass
stretches after your finger.

- Let go, and the drop flies back to its orbit.
- Push it into the others, and they get knocked aside.
- Swipe sideways across the header to spin the rings.
- Tap a drop to open the gift.

### 3. Into the camera

Scroll the profile up. The avatar shrinks and darkens, a black neck reaches down from the camera cutout and pulls it in.
The drops spiral in after it. Scroll back, and everything comes out again. The avatar in Settings does the same.

On a phone without a cutout, the avatar leaves through the top edge of the screen.

### 4. Music

When music from the profile is playing, the drops and the avatar move with the beat. On a profile with a colour, the page
dims and the drops light it up. The track sits in a small pill under the name: tap to play or pause, drag along it to
seek.

## How it works

- **On the device only.** The beat is found in the sound the player is already playing. Nothing is sent anywhere, and no
  server is needed.
- **The glass** is drawn by shaders, so it needs Android 13 or later. Older versions show flat gifts.
- **The motion** uses the same springs, orbits and limits as iOS and is calculated live on every frame. The
  [port notes](docs/port-notes.md) list what is different on Android.
- **Where it works:** in the new profile design, which is off by default. Tap the version number at the bottom of Settings
  twice, then turn on **New profile design**.

## Applying the change

`changes.patch` is the difference from the official Telegram for Android 13.4.6 at commit `4a0740dc2a`. From a checkout of
that commit:

```
git apply --check changes.patch
git apply changes.patch
```

Then build as described in the Telegram for Android README. The same code is on the
[`gift-drops` branch](https://github.com/DriedApricots/Telegram-Android/tree/gift-drops) of the fork.

The drops are in `TMessagesProj/src/main/java/org/telegram/ui/Stars/`: `ProfileGiftsView.java` draws them and handles
touch, `ProfileGiftOrbit.java` is the physics. The camera effect is `ProfileSuction.java` and `ProfileSuctionView.java` in
`ui/Components/`. The beat analysis is a separate package, `ui/profilemusic/`. The shaders are the `.agsl` files in
`TMessagesProj/src/main/res/raw/`.

## License and credits

[GNU GPL v2 or later](LICENSE), like Telegram's source code. The original design and the iOS code belong to Telegram; see
[credits](docs/credits.md). This is an unofficial project.
