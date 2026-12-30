# D merge resource

- `xml/templates`: what the automatic tests of d-merge read, and nothing else: the behaviors and characters as XML, and the
  text of the animation data. There are no skeletons and projects.
  - `actors/character`: [SOBA](https://github.com/ShikyoKira/SOBA)
  - creatures: [Nemesis Creature Behaviour Compatibility](https://www.nexusmods.com/skyrimspecialedition/mods/45966)
  - what neither has: [Pandora](https://github.com/Monitor221hz/Pandora-Behaviour-Engine-Plus). Only
    `actors/horse/behaviors/horsebehavior.xml` is made from the `.hkx` of the game.

The templates that patches are applied to (`.hkx`, `.bin`) are **not in this repository**, as they are Bethesda's: d-merge
makes them from the `.bsa` files of the user's own Skyrim. For development, `cargo xtask gen templates` does it.

- [x] Compile-time hash-mapping (`0_master`, `meshes/[...]`) by
      [`phf`](https://docs.rs/phf/latest/phf). If we create a dictionary
      of`phf`, we may be able to find the paths in O(1).

## License

- [SOBA](./LICENSES/soba/LICENSE)
- [Pandora v4 GPL3.0](./xml/templates/LICENSE.md)
