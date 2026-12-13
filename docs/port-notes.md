# Port notes

The source is the experimental profile header ("Profile v2") in [Telegram-iOS](https://github.com/TelegramMessenger/Telegram-iOS), commit `4334a025cfdfcbf10ed5d98d5f07914797e7c19f`, under `submodules/TelegramUI/Components/PeerInfo`.

## Same as iOS

- Orbit radii, tilts, sizes, springs and speed limits; collisions, throws and the pull on a held drop.
- The drop's shape, haze, rim, glints and the stars inside it.
- Beat detection: tempo, beat grid and bar phase.
- The neck shape of the suck-in and the way the avatar shrinks into it.

## Different on Android

| iOS | Android |
| --- | --- |
| Displacement filter for the lens | `RenderEffect` with an AGSL shader over a captured backdrop |
| `fwidth` for smooth edges | One screen pixel computed from the drop's scale |
| Orbit motion baked into Core Animation keyframes | The same motion computed live every frame |
| Reduce Motion | System animations off, or particles off in Telegram's power saving settings |
| Music position from the audio session | ExoPlayer's playback position |
| Dynamic Island | The camera cutout, or a pill above the screen when there is none |
| Suck-in starts with the scroll | It starts after the first 20% of the header's collapse, where the old Android effect began |
| Landscape | Telegram for Android's original avatar animation |

## Not ported

- VoiceOver elements for single drops. The drops have no TalkBack descriptions yet.
- Pointer behaviour for iPad and Mac.
- The club light's shader needs Android 13. Earlier versions only dim the page.
