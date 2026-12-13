# Gift drops on the profile for Telegram Android

Pinned gifts on a profile become drops of liquid glass that orbit the avatar. You can grab a drop, stretch it, throw it and
see the gift inside up close. Scroll up, and the avatar is pulled into the **camera cutout** together with the drops. Play
music from the profile, and everything moves with the beat.

![A drop held by a finger, and the drops shining while music plays](screenshots/01-gift-drops.png)

[Watch the demo](demo.mp4) (30 seconds, no sound).

This is an unofficial change to the open-source [Telegram for Android](https://github.com/TelegramMessenger/Telegram-Android)
client. It is not affiliated with Telegram.

## What it does

### 1. Gifts in orbit

Gifts pinned to a profile circle the avatar on three tilted rings, passing behind it and in front of it.

![Four gifts in glass drops around the avatar](screenshots/02-orbits.png)

- Each drop is clear glass: the avatar, the name and the header's emoji pattern bend as it passes over them.
- Drops are seen through each other when one passes over another.
- A drop lights the edge of the avatar and the buttons it comes close to.
- Small stars float inside and lag behind when the drop moves.

### 2. Holding a gift

Touch a drop and it grows under your finger. Drag it anywhere on the screen: the glass stretches after the finger.

![A held drop: the gift is larger, the name bends behind the glass](screenshots/03-hold-a-gift.png)

- Let go, and the drop flies back to its orbit.
- Push it into the others, and they get knocked aside.
- Swipe sideways across the header to spin the rings.
- Tap a drop to open the gift.

### 3. Into the camera cutout

Scroll the profile up. The avatar shrinks and darkens, a black neck reaches down from the camera cutout and pulls it in, and
the drops spiral in after it, still bending what is under them. Scroll back, and everything comes out again. The avatar in
Settings does the same.

![The avatar and the drops going into the camera cutout](screenshots/04-into-the-camera.png)

On a phone without a cutout, the avatar leaves through the top edge of the screen.

### 4. Music

While music from the profile is playing, the drops and the avatar move with the beat. On a profile with a colour, the page
dims and the drops light it up.

![Music is playing: the page is dark and the drops shine](screenshots/05-music.png)

The track sits in a small pill under the name: tap it to play or pause, drag along it to seek.

## Where to find it

The drops are part of the new profile design, which is off by default. Tap the version number at the bottom of Settings twice,
then turn on **New profile design**.

## How it works

The motion and the look are ported from the experimental profile in
[Telegram for iOS](https://github.com/TelegramMessenger/Telegram-iOS) (commit `4334a025cf`), and fitted to Android and to the
phone's own camera cutout.

### The motion

- Every gift is a body on a ring, with a spring that brings it back. Collisions, throws and the pull on a held drop use the
  same limits as iOS.
- It is calculated live on every frame, so a drop can be caught at any moment. iOS bakes the orbits into keyframes.

### The glass

- The page behind a drop is captured and bent by a shader: the middle magnifies, the rim squeezes the picture into a ring.
- Drops are drawn from the farthest to the nearest, and each one's glass gets the drops already drawn under it. That is why a
  gift stays visible behind another one.

### The music

- The beat is found in the sound the player is already decoding. The track is not decoded twice, nothing is sent anywhere and no
  server is needed.
- The tempo is fitted again every second, so the drops stay in step after a seek or a change of rhythm. The first seconds of a
  track pass without the light, while there is not enough sound to find the beat.

### What differs from iOS

| iOS | Android |
|---|---|
| Displacement filter for the lens | `RenderEffect` with an AGSL shader over a captured backdrop |
| Orbits baked into Core Animation keyframes | The same motion calculated on every frame |
| Dynamic Island | The camera cutout, or the top edge of the screen when there is none |
| The avatar moves from the start of the scroll | It starts after the first 20% of the header's collapse |
| Reduce Motion | System animations off, or particles off in Telegram's power saving settings |

## Limitations

- Tested only in an Android emulator so far, not on a range of phones.
- The glass and the light need Android 13. Older versions show flat gifts, and music only dims the page.
- Single drops have no TalkBack descriptions yet.
- In landscape the avatar keeps Telegram's original animation.

## Applying the change

`changes.patch` is the difference from the official Telegram for Android 13.4.6 at commit `4a0740dc2a`. From a checkout of that
commit:

```
git apply --check changes.patch
git apply changes.patch
```

Then build as described in the Telegram for Android README. The patch touches the profile, Settings and the music player. The
drops are in `TMessagesProj/src/main/java/org/telegram/ui/Stars/`, the camera effect is in `ProfileSuction.java` and
`ProfileSuctionView.java` under `ui/Components/`, the beat analysis is in `ui/profilemusic/`, and the shaders are the `.agsl`
files in `TMessagesProj/src/main/res/raw/`.

The [`src`](src) folder is only for reading the code on GitHub: the files the patch adds, and `ProfileGiftsView.java`, where most
of the drops' code is. Changes to the other files, such as the profile screen and the player, are only in `changes.patch`, so
build from the patch.

## Credits

- The original design and the iOS code belong to Telegram. The code here is under [GNU GPL v2 or later](LICENSE), like both
  Telegram apps. It was written with the help of Claude by Anthropic.
- "Alexander" in the pictures and the demo is not a real account. The profile, and the change of its colour during the music, were
  made only for the video and are not in `changes.patch`.
- The duck sticker, the emoji pattern and the gift artwork belong to Telegram and are not covered by this repository's license.
