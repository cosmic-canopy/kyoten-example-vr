# kyoten VR example (Meta Quest)

A VR game for **Meta Quest**, built on [kyoten](https://kyotenengine.com), and a starting point for your own: the
kyoten engine manager offers each example as a project you can download and build on. It consumes the engine the way
any game would, so the engine is exercised from the outside and never shaped around one game.

**Status:** seeded. It builds and runs on the desktop and prints `vr example (Meta Quest), on kyoten`. How kyoten
reaches the headset, through **WebXR in the Quest browser** (web first) or **OpenXR in a native Android build**, or
both, is decided in kyoten's design spike (`docs/design/xr.md` in the kyoten repository). kama has no Android target
or XR binding yet, so that design is new ground.

## Building it today

**Each kyoten example is its own repository.** The engine is not published yet, so this one depends on it by path
(`"kyoten": { "path": "../../../engine" }`) and builds **inside a kyoten checkout, as `examples/games/vr`**. kyoten's `.gitignore`
leaves `examples/games/` out, so examples never weigh on an engine-only checkout.

```sh
git clone https://github.com/cosmic-canopy/kyoten.git kyoten
cd kyoten
git clone https://github.com/cosmic-canopy/kyoten-example-vr.git examples/games/vr
kama pkg install examples/games/vr/kama.json
kama run examples/games/vr/kama.json            # prints "vr example (Meta Quest), on kyoten"
```

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
