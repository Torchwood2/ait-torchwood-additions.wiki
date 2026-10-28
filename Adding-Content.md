# Adding Content

ATA's exteriors, desktops and sonics are mostly plain data files, so you can add more with a data pack and a resource pack — or by editing ATA's source. Paths below are inside `src/main/resources` (or a data/resource pack).

## A new desktop

1. Build the interior and save it as a structure (`.nbt`) with a structure block.
2. Put it at `data/ata/structures/interiors/<name>.nbt`.
3. Add `data/ata/desktop/<name>.json`:
   ```json
   { "id": "ata:<name>" }
   ```
4. Add a preview picture at `assets/ata/textures/desktop/<name>.png`.
5. Add its name to `assets/ata/lang/en_us.json`: `"desktop.ata.<name>": "My Desktop"`.

## A new look for one of AIT's exteriors

This reuses an AIT shape with your own texture. Add `data/ata/exterior/<name>.json`:

```json
{
  "id": "ata:<name>",
  "category": "ait:exterior/police_box",
  "parent": "ait:exterior/police_box/default",
  "texture": "ata:textures/exterior/<name>.png",
  "emission": "ata:textures/exterior/<name>_emission.png"
}
```

Use AIT's texture for that shape as a template (same size and layout). The emission texture holds the parts that glow; make it fully transparent if nothing should glow. Add `"exterior.ata.<name>": "My Exterior"` to the lang file.

Other categories you can use: `ait:exterior/booth`, `ait:exterior/classic`, `ait:exterior/capsule`, `ait:exterior/tardim` (with the matching `…/default` or `…/prime` parent).

## A new exterior shape (new model)

New shapes need Java, because AIT only reads Bedrock models from data packs. ATA's shapes are in:

- `exterior/ATAExteriors.java` — each shape is a `Shape`: its id, variant names, whether it has double doors, its door sound, and where its see-through doorway sits.
- `client/exterior/ATAExteriorModels.java` — the models, as Blockbench *Java Entity* exports (Yarn mappings).
- `client/exterior/ATAExteriorsClient.java` — which model each shape uses, which parts are its doors and how they move, and the scale.

Textures go in `assets/ata/textures/exterior/<shape>/<variant>.png` and `<variant>_emission.png`. Models are drawn so that 16 pixels is one block; a scale under 1 shrinks oversized models (the K2/K6 booths use 0.875, the Blueberry Box 0.66).

## A new sonic casing

Add `data/ata/sonic/<name>.json`:

```json
{
  "id": "ata:<name>",
  "models": {
    "inactive": "ata:item/sonic/<name>",
    "interaction": "ata:item/sonic/<name>_interaction",
    "overload": "ata:item/sonic/<name>_overload",
    "scanning": "ata:item/sonic/<name>_scanning",
    "tardis": "ata:item/sonic/<name>_tardis"
  },
  "loyalty": { "type": "NEUTRAL" }
}
```

Put the five item models in `assets/ata/models/item/sonic/` (they **must** be in that folder for AIT to load them; one model can be used for all five). `loyalty` is the TARDIS loyalty needed to unlock it: `NEUTRAL`, `COMPANION`, `PILOT` or `OWNER`. Add `"sonic.ata.<name>": "My Sonic"` to the lang file.

## Travel animations and sounds

- Takeoff/landing animations: `data/ata/fx/animation/type/<name>.json` (with `"expected_state": "demat"` or `"mat"`), using a keyframe file from `data/ata/fx/animation/keyframes/`. The keyframe file's `timeline` sets how long the phase lasts.
- Flight sounds: `data/ata/fx/flight/<name>.json`.

Look at `type70_*.json` and `onion_*.json` for examples.
