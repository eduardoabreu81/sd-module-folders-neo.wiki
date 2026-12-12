# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-module-folders-neo/releases).

## v0.1.0 - First Release

- **Every name in the VAE / Text Encoder dropdown gets its group in front**, `VAE ·` or `TE ·`, so a VAE and a text encoder from the same folder are easy to tell apart
- **VAEs first, then text encoders**, each ordered by folder and then by filename, also for folders added with `--vae-dirs` / `--text-encoder-dirs` outside `models/`
- **Only the text and order change** - the value behind each choice is still Forge Neo's own, so presets, the API, infotext and model loading work as before
