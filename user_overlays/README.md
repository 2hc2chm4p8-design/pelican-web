# DarcyFlame hi-fi overlays: how to add your own PNGs

Every major asset has an overlay **slot**. Each slot can take up to three images, named `<slot>__<layer>.png` (two underscores):

| Layer | File | What it does |
|---|---|---|
| albedo | `<slot>__albedo.png` | The high-res picture glued 1:1 to the surface (RGB; alpha = coverage) |
| mask | `<slot>__mask.png` | **R** = reflective (water, wet, polished) · **G** = light hole (light shines through from behind) · **B** = roughness |
| light | `<slot>__light.png` | Optional: the colour of the light *behind* the holes (default warm white) |

## Slots in stage 1

| Slot | Surface | One image covers | Default fade (full → gone) | Mode |
|---|---|---|---|---|
| `ring_land` | Land band (inner surface) | 1309 m around × 1300 m across (the whole band width) | 40 m → 900 m | detail (multiplies the live terrain colour) |
| `ring_hull` | Outer hull + hull ribs | 163.6 m × 162.5 m tile | 400 m → 6 km | replace |
| `ring_wall` | Rim walls (inner, top and outer faces) | 260 m × 260 m tile (image top = wall top) | 600 m → 9 km | replace |
| `cockpit_console` | Console, overhead and sill panels | atlas 2048×1024: rows 0–37.5 % upper console face, 37.5–75 % lower face, 75–100 % overhead (left half) / right sill (right half) | 0.9 m → 3 m | replace |
| `cockpit_glass` | Canopy dirt (mask only, R channel) | one pane 0..1 | always | — |

Square power-of-two sizes are best (1024, 2048, 4096). Make tiles seamless left↔right and top↔bottom.

## Way 1: no Godot needed (on the hosted link)

Put the files in the `user_overlays/` folder next to `index.html`, list them in `user_overlays/overlays.json`, and upload the folder again:

```json
{
  "files": ["ring_land__albedo.png", "ring_land__mask.png"],
  "params": {
    "ring_land": { "hifi_near": [60, 1200], "hifi_mode": 0, "hifi_sharpen": 0.8 }
  }
}
```

PNG, JPG and WebP all work. Or keep them somewhere else and add `?ov=https://your.host/folder/` to the link (that host must allow CORS).

## Way 2: in the Godot project

Drop the PNG into `res://overlays/` with the same name, overwriting the generated one, then export again (`tools/export.sh`). Set the import to **Lossy** or **Lossless** with mipmaps on. Do not use VRAM-compressed import, because iPhone Safari cannot read the desktop formats.

## Per-slot parameters (shader uniforms, all optional)

`hifi_near` (vec2, metres), `hifi_opacity`, `hifi_mode` (0 replace / 1 detail), `hifi_reflect`, `hifi_light_color`, `hifi_light_power`,
`hifi_refract` (how far the light behind shifts with view angle; it grows as opacity drops), `hifi_light_depth`, `hifi_sharpen`,
`hifi_soften` (bokeh), `hifi_motion_blur` (along the real camera motion), `hifi_vib` (shimmer under airframe vibration).

The shader is `res://shaders/hifi_overlay.gdshaderinc`. To give a new asset an overlay: `#include` it in the asset's shader, call `hifi_apply(uv, live_colour, live_roughness, distance, VERTEX, VIEW, unlit)`, then register the material with `hifi.register("my_slot", material)`.

To regenerate the built-in PNGs, run `python3 tools/gen_textures.py`.
