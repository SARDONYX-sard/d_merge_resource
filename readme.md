# D merge resource

- `assets/templates`: what the patches are applied to.
  - `animationdatasinglefile.bin`, `animationsetdatasinglefile.bin`: the animation data, made from the text in
    `xml/templates` by `cargo xtask gen anim-data` of d-merge. To change it, edit the text.
  - `*.hkx`: the behaviors of the game. **They are not in this repository**, as they are Bethesda's: d-merge takes
    them from the `.bsa` files of the user's own Skyrim. For development, `cargo xtask gen templates` does it.
  - the other `*.bin`: the templates of older versions of d-merge. The current one does not read them.
- `xml/templates`: the XML templates of Pandora, which tests compare with, and the text of the animation data.

- [x] Compile-time hash-mapping (`0_master`, `meshes/[...]`) by
      [`phf`](https://docs.rs/phf/latest/phf). If we create a dictionary
      of`phf`, we may be able to find the paths in O(1).

## License

- [SOBA](./assets/deps/soba/LICENSE)
- [Pandora v4 GPL3.0](./xml/templates/LICENSE.md)
