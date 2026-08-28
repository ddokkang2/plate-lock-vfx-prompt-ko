# Physics and conflict rules

Read only the sections relevant to the requested effect.

## Impact or explosion

Define the entry direction, impact surface, core flash, fireball if allowed, smoke and dust expansion, debris origin, shockwave, local light, and residue.

- A crater or broken surface is a permanent geometry change. It requires explicit permission for the impact region.
- Rail, wall, glass, and vehicle fragments imply source-object destruction. Do not combine them with an unconditional keep lock on the same object.
- Interactive light may affect protected surfaces without redesigning them; keep it brief, local, and physically motivated.
- Do not add fire, supernatural energy, secondary explosions, or camera shake unless requested.

## Structural collapse

Anchor damage to the original structure. Use load path, gravity, fracture, falling debris, dust, and progressive loss of support.

- Do not create duplicate buildings or replacement architecture.
- Do not make the whole building float, explode in mid-air, or hinge as one rigid object unless requested.
- Specify whether collapse is facade-only, partial, floor-by-floor, or total.
- Keep debris and dust behind protected foreground subjects unless the user explicitly allows occlusion.

## Smoke, dust, and atmosphere

Specify source, density, direction, depth layer, dissipation, and the maximum allowed occlusion.

- “Do not obscure the subject” means the matte stays readable throughout.
- “Natural integration” does not authorize a global color-grade or weather change.
- Residual smoke must remain temporally coherent and attached to the event location.

## Collision or object damage

State which object may deform and which nearby objects are protected. Separate contact deformation, detached pieces, secondary motion, and aftermath.

- Preserve original vehicle or prop motion until the authorized contact time.
- Do not duplicate wheels, doors, windows, or debris sources.
- Keep damage within the named object and contact region.

## Conflict resolution pattern

Use this order:

1. Quote the two conflicting requirements briefly.
2. Explain the physical conflict in one sentence.
3. Ask for the smallest decision that resolves it.
4. If useful, provide a safe draft that adds only non-destructive overlay FX.

Example:

```text
[확인 필요]: “철로 완전 보존”과 “레일 파편·크레이터 생성”은 동시에 성립할 수 없습니다. 착탄 지점의 철로 변형을 허용할지, 철로는 유지하고 자갈·먼지 FX만 추가할지 확인이 필요합니다.
```
