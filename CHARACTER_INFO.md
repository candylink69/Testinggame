# CHARACTER_INFO — lana.glb (Zombiland_Character_v1)

Last updated: 2026-12-22  
Source: user-provided `gltf.report` output for `lana.glb`  
Dummy test repo purpose: rig/pose/pose-system verification before building full game.
Runtime: Three.js r160 `GLTFLoader`, mobile browser (landscape).

## 1. File & Export Facts

- File name: `lana.glb`
- File size: `10,164,120 bytes` (~9.69 MiB)
- Format: binary glTF 2.0 (GLB)
- Generator: `THREE.GLTFExporter r183`
- JSON chunk: `99.4 KB`
- Binary buffer: `9.6 MB`
- Scene counts: 1 scene, 116 nodes, 345 accessors, 345 buffer views,
  0 samplers, 0 cameras
- Extensions: none
- Open time in report viewer: 317 ms
- Project / scene root path (as shown in report):
  `New Project 12 -> Zombiland_Character_v1 -> Scene -> Character_Root`

## 2. Dimensions / Bounding Box / Orientation

- Bounding box:
  `-0.28641, -0.012374, -0.16315` to `0.2851, 1.7155, 0.46056`
- Dimensions:
  - `0.5715 x 1.728 x 0.6237 m`
  - `1.875 x 5.669 x 2.046 ft`
- Height: `1.728 m` (human-sized; good for game)
- Feet Y min: `-0.012374` (almost ground; test app auto-lifts model by +0.012)
- Facing direction: `+Z` (toes extend to `+0.46056`, back to `-0.16315`)
- Root pivot: feet/ground origin

## 3. Geometry Summary

- Vertices: `164,405`
- Triangles: `55,655`
- Primitives: `18`
- Meshes: `18`
- Materials: `18`
- Textures: `0` (materials likely color-only; no image textures)
- Skins: `1`
- Animations: `1` (clip name/duration not shown in report)

### Mesh table

| Mesh | Prims | Vertices | Triangles | Used | Attributes |
|---|---:|---:|---:|---|---|
| Mesh 0 (Body / prisma-m8) | 1 | 98,826 | 32,942 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 1 (Face_Brows / prisma-m9) | 1 | 792 | 264 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 2 (Face_Lids / prisma-m10) | 1 | 864 | 288 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 3 (Face_Lips / prisma-m11) | 1 | 3,216 | 1,072 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 4 (Hair / prisma-m12) | 1 | 22,128 | 7,376 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 5 (Outfit_Belt / prisma-m13) | 1 | 2,358 | 786 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 6 (Outfit_Boots / prisma-m14) | 1 | 13,632 | 4,544 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 7 (Outfit_Shorts / prisma-m15) | 1 | 6,600 | 2,200 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 8 (Outfit_Socks / prisma-m16) | 1 | 1,590 | 530 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 9 (Outfit_Top / prisma-m17) | 1 | 8,319 | 2,773 | 1x | POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0 |
| Mesh 10 (Eye L Sphere / prisma-m4) | 1 | 760 | 360 | 1x | POSITION, NORMAL, TEXCOORD_0 |
| Mesh 11 (Eye L Iris / prisma-m5) | 1 | 760 | 360 | 1x | POSITION, NORMAL, TEXCOORD_0 |
| Mesh 12 (Eye L Pupil / prisma-m6) | 1 | 760 | 360 | 1x | POSITION, NORMAL, TEXCOORD_0 |
| Mesh 13 (Eye L Cornea / prisma-m7) | 1 | 760 | 360 | 1x | POSITION, NORMAL, TEXCOORD_0 |
| Mesh 14 (Eye R Sphere / prisma-m0) | 1 | 760 | 360 | 1x | POSITION, NORMAL, TEXCOORD_0 |
| Mesh 15 (Eye R Iris / prisma-m1) | 1 | 760 | 360 | 1x | POSITION, NORMAL, TEXCOORD_0 |
| Mesh 16 (Eye R Pupil / prisma-m2) | 1 | 760 | 360 | 1x | POSITION, NORMAL, TEXCOORD_0 |
| Mesh 17 (Eye R Cornea / prisma-m3) | 1 | 760 | 360 | 1x | POSITION, NORMAL, TEXCOORD_0 |

## 4. Sockets (attach points already rigged)

- `Socket_Holster_Pistol`
- `Socket_Utility_Belt`
- `Socket_Hand_Left`
- `Socket_Hand_Right`
- `Socket_Back_Melee`
- `Socket_Back_Rifle`
- `Socket_Backpack`

Use: weapons/items can be attached directly to these sockets.
Test app shows yellow markers when `SOCK` toggle is ON.

## 5. Animation Clip Note

- Report shows `Animations (1)`.
- User did NOT intentionally create an animation; likely accidental/default clip from export.
- **Test app deliberately IGNORES it**: no `AnimationMixer`, no clip playback.
- All poses are procedural: code aims bones by world direction + root transforms.
- If later we want to use clips, this policy can change, but for now ignore.

## 6. Node Hierarchy (as reported)

```text
New Project 12
└ Zombiland_Character_v1
  └ Scene
    └ Character_Root
      └ Body
        └ prisma-m8 (Mesh 0, skin 0)
        └ Face_Brows
          └ prisma-m9 (Mesh 1, skin 0)
        └ Face_Lids
          └ prisma-m10 (Mesh 2, skin 0)
        └ Face_Lips
          └ prisma-m11 (Mesh 3, skin 0)
        └ Hair
          └ prisma-m12 (Mesh 4, skin 0)
      └ hip
        └ leftThigh
          └ leftCalf
            └ leftFoot
              └ leftFootToe
              └ leftFootTip
          └ leftThighTwist
        └ rightThigh
          └ rightCalf
            └ rightFoot
              └ rightFootToe
              └ rightFootTip
          └ rightThighTwist
        └ Socket_Holster_Pistol
        └ Socket_Utility_Belt
        └ waist
          └ chest
            └ shoulder
            └ leftShoulder
              └ leftUpperArm
                └ leftForearm
                  └ leftForearmTwist
                  └ leftHand
                    └ leftIndex1 -> leftIndex2 -> leftIndex3
                    └ leftLittle1 -> leftLittle2 -> leftLittle3
                    └ leftMiddle1 -> leftMiddle2 -> leftMiddle3
                    └ leftRing1 -> leftRing2 -> leftRing3
                    └ leftThumb1 -> leftThumb2 -> leftThumb3
                    └ Socket_Hand_Left
                └ leftUpperArmTwist
            └ neck
              └ head
                └ top
            └ rightShoulder
              └ rightUpperArm
                └ rightForearm
                  └ rightForearmTwist
                  └ rightHand
                    └ rightIndex1 -> rightIndex2 -> rightIndex3
                    └ rightLittle1 -> rightLittle2 -> rightLittle3
                    └ rightMiddle1 -> rightMiddle2 -> rightMiddle3
                    └ rightRing1 -> rightRing2 -> rightRing3
                    └ rightThumb1 -> rightThumb2 -> rightThumb3
                    └ Socket_Hand_Right
                └ rightUpperArmTwist
            └ Socket_Back_Melee
            └ Socket_Back_Rifle
            └ Socket_Backpack
      └ Outfit_Belt
        └ prisma-m13 (Mesh 5, skin 0)
      └ Outfit_Boots
        └ prisma-m14 (Mesh 6, skin 0)
      └ Outfit_Shorts
        └ prisma-m15 (Mesh 7, skin 0)
      └ Outfit_Socks
        └ prisma-m16 (Mesh 8, skin 0)
      └ Outfit_Top
        └ prisma-m17 (Mesh 9, skin 0)
      └ Group (Eye L: Sphere/Iris/pupil/cornea -> Mesh 10-13)
      └ Group (Eye R: Sphere/Iris/pupil/cornea -> Mesh 14-17)



      ## 8. How the Test App Uses This GLB (UPDATED)

- Loads ./lana.glb with GLTFLoader. Ignores gltf.animations completely (no AnimationMixer).
- Pose system: Rest pose (baseQ) + explicit character-space delta rotations.
- NO setFromUnitVectors / NO pickChild (fixes upper-body 180° twist & zombie limb roll).
- Spine/head: waist/chest/neck/head small X lean, Y twist, Z roll deltas.
- Legs: left/rightThigh X swing + Z spread, Calf X knee bend, Foot X counter-pitch (toes forward).
- Arms: Z adduction auto-computed from rest T/A-pose (baseArmZL/baseArmZR) -> X swing ->
  Y inward for gun/hand-up poses. Elbow bends around X.
- Order used: Euler 'YXZ' (matrix R_y * R_x * R_z => applies Z first, then X, then Y).
- Root charRoot handles facingYaw/crouch/sit/sleep/jump; children inherit via restRelCharQ math.
- Sockets shown as yellow spheres when SOCK ON. Fire uses Socket_Hand_Right.
- RIG debug panel applies post-local extra quaternion offsets (stored in localStorage lana_debug_offsets).
