---
name: xxd-panel-407
description: "XXD Panel 407｜Pixel Wayfinding: keeps the photograph in the upper half and turns the lower half into a full-bleed field of large square pixels. Square blocks distil the photo’s main colours and spatial layers, with staggered values and vertical stretches like an enlarged low-resolution image. Clear high-key colour uses neighbouring hues with occasional near-complementary accents. Small black archive labels scatter on an asymmetric modular grid, some vertical, each pairing a solid square and number with a short description of a specific object, action or place. Text may use any language; Chinese uses simplified characters, and small English may accompany it. Each poster restarts its numbering. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-407 or asks for a bright pixel mosaic, vertical pixel stretch or wayfinding-label poster from a photo."
---

# XXD Panel 407

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph’s true photographic look. In the lower half, the photo’s spatial layers and main colour masses become a full-bleed field of square colour blocks. Their values stagger and some pixels stretch vertically, making the image read like a low-resolution photograph enlarged to an extreme; hues change with the source while brightness and chroma stay high and clear. Neighbouring hues unify the field, with occasional near-complementary accents. A modular grid supports asymmetric balance. Small black labels of the same size scatter along its column lines at the left and right edges and through the middle, with some set vertically. Each begins with a solid black square and combines an archive number with a one-line description; titles name a specific object, action or place in the photo, without reflection. Text may be in any language; Chinese uses simplified characters, and small English may sit alongside as accompaniment. Numbering restarts for each poster. Reject a non-photographic upper half, a lower half without the square pixel field, dark or muted colour, labels without their black square, reflective titles, inconsistent label sizes, or Chinese text in traditional characters.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-407/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-407-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
