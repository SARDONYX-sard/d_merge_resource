# D merge resource

- `assets/templates`: what the patches are applied to, the behaviors and the animation data of the game. **They are not
  in this repository**, as they are Bethesda's: d-merge makes them from the `.bsa` files of the user's own Skyrim. For
  development, `cargo xtask gen templates` does it.
- `xml/templates`: the XML templates of Pandora, which tests compare with, and the text of the animation data.

- [x] Compile-time hash-mapping (`0_master`, `meshes/[...]`) by
      [`phf`](https://docs.rs/phf/latest/phf). If we create a dictionary
      of`phf`, we may be able to find the paths in O(1).

## License

- [SOBA](./assets/deps/soba/LICENSE)
- [Pandora v4 GPL3.0](./xml/templates/LICENSE.md)
