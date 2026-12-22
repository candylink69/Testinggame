
---

## 🎮 Kaise test karna hai

1. GitHub pe repo banao (e.g. `character-rig-test`) → ye 3 files push karo (`index.html`, `lana.glb`, `CHARACTER_INFO.md`).
2. Repo → **Settings → Pages → Branch: main / root → Save**.
3. `https://<username>.github.io/character-rig-test/` phone me kholo (landscape).
4. Loading ke baad:
   - **Left joystick**: andar wale dashed circle tak = walk, usse bahar boundary tak = run.
   - **Right joystick**: camera ghumao.
   - **Buttons**: JUMP, CROUCH, SIT, SLEEP, TURN 180°, GUN POSE, HAND L, HAND R, FIRE (gun pose + tracer + flash + sound).
   - **Top toggles**: AUTO rotate, SKEL (skeleton lines), SOCK (socket markers), GRID, RIG (bone debug sliders), INFO (GLB data), CAM reset.
5. Agar fingers/head/spine me koi pose thoda off lage to **RIG** panel kholo → bone select karo → X/Y/Z sliders se tune karo → **Copy JSON** dabao → wo JSON mujhe bhej do, main code me bake kar dunga.

**Note:** GLB me jo 1 animation clip hai, wo code use nahi karta — koi `AnimationMixer` nahi hai, isliye wo accidental clip play nahi hogi. Saari movement situational/procedural hai jaise tumne bola.
