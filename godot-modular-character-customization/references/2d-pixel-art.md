# 2D pixel-art variant

Load this file when working with sprites, atlases, `Skeleton2D`/`Bone2D`, palettes, or pixel snapping.

## Rig and parts

- Use `Skeleton2D` + `Bone2D`, or simple slot marker nodes for a cutout style. All part sprites hang off those slots.
- Do not give each part its own `AnimationPlayer` timeline unless it is the same shared timeline. Independent timelines drift and break the silhouette.
- Hair, face, glasses, hat, torso, pants, and shoes are separate sprite layers with explicit `z_index` values.

## Pixel integrity

- Keep every part pivot on integer pixel coordinates. Sub-pixel transforms cause seams, shimmer, and mismatched outlines.
- Use `TextureFilter.NEAREST`, integer camera offsets, and avoid fractional scaling. If scaling is unavoidable, snap to integer pixel steps and redraw pivots.
- Atlas frames for all parts of one slot must share frame size and pivot convention.

## Palette and skin tone

- Use a shared palette texture or a palette-swap shader. Do not recolor each sprite independently.
- One skin-tone palette index covers face, neck, hands, and any exposed leg/foot. Hair color is a separate index so style and color stay independent.
- Store palette indices in `CharacterProfile`, not in sprite metadata scattered across scenes.

## Body types

- `slim`, `proportional`, and `chubby` are separate sprite sets with the same bone lengths. Do not fake a body type by non-uniform scaling a single set; pixel art will break.
- Legs and pants must come from the same body-type set. Thigh width and pant cuff width must meet at the same knee/ankle cut line.
- Shoes: each body-type set defines a foot-slot offset. Barefoot is a frame/state in the shoe set, not an empty node.

## Accessories

- Glasses and hats attach to the head slot. Define one anchor pixel per head frame; keep the anchor on the skeleton, not on the hair sprite.
- Hair style changes must not move the accessory anchor.

## Layering

Keep one ordering table, for example:

1. back hair
2. body / outfit
3. neck
4. face
5. front hair
6. glasses
7. hat

Change `z_index` through that table instead of scattering values across scenes.

## Swapping

- `set_profile()` hides all frames in a slot, then shows the selected frame. Do not toggle `visible` every frame.
- Cache sprite references in a `Dictionary[StringName, Sprite2D]` filled in `@onready var`.
- Use named methods or `CONNECT_ONE_SHOT` for swap signals; avoid lambdas on long-lived SignalBus emitters.

## 2D checklist

- [ ] Integer pivots and camera offsets; `NEAREST` filter; no fractional scaling.
- [ ] One shared palette; skin-tone index covers face, neck, hands, and exposed feet.
- [ ] Body-type sets share bone lengths; legs, pants, and shoes come from the same set.
- [ ] Accessory anchors live on bones; one explicit `z_index` table.
- [ ] Barefoot, no hat, and no glasses are explicit frames/states that keep offsets intact.
