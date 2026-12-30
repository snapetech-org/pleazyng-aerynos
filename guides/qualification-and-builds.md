[Pleazyng for aerynOS](../README.md) / [Guides](README.md) / Qualification and builds

# Qualification and builds

- [Build the recipe](#build-the-recipe)
- [Qualification history](#qualification-history)
- [Native input qualification](#native-input-qualification)

## Build the recipe

On a configured aerynOS Boulder host:

```sh
git clone https://github.com/snapetech-org/pleazyng-aerynos.git
cd pleazyng-aerynos/recipe
boulder build stone.yaml
```

The `pkg/` directory is required; keep it beside `stone.yaml`.

## Qualification history

The initial seed package is **3.0.22+181**, package release **1**, built from source
snapshot `a13b139cd75b8521deedb8dc8ee00928754aac11`. The release carries the exact
tested `.stone`, Moss index, original flat application archive, SHA-256 list and
complete Pleazyng source archive. [Native input pins](../source-inputs) identify
separately built components; their build scripts, licenses and upstream source
locations are retained in the source archive and installed notices.

Boulder build, Moss upgrade, 402 ELF dependency checks, visible H.264 playback,
audio, pause/seek/fullscreen and persisted connection pass. With no preference,
DV/FEL and compatibility fallback are On. An explicit Off survives upgrade.
The authored Profile 7 BL+EL fixture displays via `opengl-next`. Rejecting only
experimental renderer creation with the [QA shim](../evidence/render-fault.c)
selects legacy `opengl` automatically and still displays the pattern. The shim
is removed after testing and is not part of the package.

This is software rendering in a VM. Physical HDR output, hardware decoding and
full FEL reference picture accuracy are unqualified. This preview has no release
attestation and is not an all-platform core application release.

The immutable v3.0.7 input failed visible-video QA and is not distributed here.
See the [historical record](https://github.com/snapetech-org/pleazyng/blob/main/docs/maintainers/aerynos-qualification.md).

## Native input qualification

Fresh sign-in uses a real pointer click in the observed password field before
keyboard typing. A semantic accessibility Tap alone can leave the native
Wayland window without keyboard focus. The QA harness also keeps one
accessibility client connected throughout the scenario; repeated short-lived
clients reproduced a GTK event-listener crash during key navigation.

The seed bundle separately lacked its input-method module cache. New recipes
build and relocate the cache against all shipped GTK modules, preserving locale
input methods. No simple input-method override is part of qualification.

The corrected fresh native scenario passes locally. Each published snapshot's
qualification receipt lists its own completed checks. Earlier seed
saved-connection results do not retroactively establish fresh-login qualification.

[All guides](README.md) · [Back to Pleazyng for aerynOS](../README.md)
