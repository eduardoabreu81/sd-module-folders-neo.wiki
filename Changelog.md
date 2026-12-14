# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-module-folders-neo/releases).

## v0.2.0 - Runs On reForge

- **Runs on reForge** - on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6) the **SD VAE** and **Text Encoder** dropdowns are ordered by folder, and a VAE in a subfolder shows its folder in front of its name; no reForge file is changed
- **The setting says what it does** - same place in Settings, with a label for the WebUI it runs on, and no setting at all where the extension cannot work
- **Forge Neo unchanged** - the VAE / Text Encoder dropdown is grouped as in v0.1.0

## v0.1.0 - First Release

- **Every name in the VAE / Text Encoder dropdown gets its group in front**, `VAE ·` or `TE ·`, so a VAE and a text encoder from the same folder are easy to tell apart
- **VAEs first, then text encoders**, each ordered by folder and then by filename, also for folders added with `--vae-dirs` / `--text-encoder-dirs` outside `models/`
- **Only the text and order change** - the value behind each choice is still Forge Neo's own, so presets, the API, infotext and model loading work as before
