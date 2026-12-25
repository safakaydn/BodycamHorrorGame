# At Dawn

Psychological thriller / drama by Real Interactive Studio. First-person, bodycam-style POV.
Unreal Engine + C++. Module name: `BodycamHorrorGame`.

- Two playable characters: a Policeman and a Kid
- Lots of cutscenes, few scripted mechanics, no NPC dialogue
- No deadlines. This is an individual project, so don't push timelines.
- Story and enemy/threat type are NOT decided. Ask, don't assume.

## Current status

Update this section at the end of every session.

**Now: hands and pistol integration.** UE 5.9 and the Unreal MCP connection both work.
`BodycamHorrorGame_UE59` is now the main working folder, on branch `upgrade/ue-5.9` until the upgrade is merged.
The original 5.6 project is in `BodycamHorrorGame`. It is the backup: never edit it.

Upgrade checklist:

- [x] Commit hands and pistol work on `feature/pistol-component` (local commit, not pushed)
- [x] Copy the project and create the upgrade branch
- [x] Confirm Visual Studio 2022 is 17.14 or newer
- [x] Install UE 5.9
- [x] Switch the copy to 5.9 and regenerate project files
- [x] Fix C++ build errors
- [x] Test movement, camera shake, flashlight, interaction, pistol
- [x] Enable the Unreal MCP plugin and connect Claude Code
- [ ] Merge the upgrade

**Next task:** hands and pistol integration. `SK_Hands` and `ABP_Hands` already exist in
`Content/BP/Hands/`, but check what state they are in before building on them. The goal is to attach the
pistol to the hands with a socket. At the last documented session it was attached to `FPCamera` at a
placeholder position.

## How to work with me

- Explain first, then code. Tell me what a change does and why before making it.
- One small step at a time. Stop after each step and wait for me to confirm.
- Say clearly when I should NOT compile, open or run something yet.
- Follow my instructions literally. If something is unclear, ask.
- If I raise a design question in the middle of a task, pause and settle it before continuing.
- When planning a new system, say whether we need to get assets before or after coding it.
- Write natural code. Don't over-engineer unless told so.

## Rules

- New C++ classes: I create them with the Unreal Editor's "New C++ Class" wizard. Don't create class files by hand or ask me before doing it.
- Move or rename assets only inside the Unreal Content Browser, then update redirectors. Never through File Explorer or the shell.
- Never edit Fab assets in place if it isn't required. Duplicate them into `Content/BP/` first.
- `Content/FPS_Pistol_Animations/` is a purchased Fab pack and is gitignored. Don't commit it or move it unless otherwise told so.
- Commit before changing Blueprints or other assets through the editor. Asset changes can't be reviewed line by line.
- Don't commit or push unless I ask.
- IntelliSense errors can be noise. Trust the real build output.
- Copyright header for source files: `// Copyright belongs to Real Interactive Studio, 2025`

## Architecture

`ABodycamCharacter` is the player character. Its behaviour is split into components:

| Component | Job |
| --- | --- |
| `UBodycamShakeComponent` | Headbob, breathing (Perlin noise), strafe roll, jump/landing kicks |
| `UAimOffsetComponent` | Always-on free aim. `Look()` goes through `ConsumeLookInput()` |
| `UFlashlightComponent` | Scene component that owns the spotlight, with sway and kicks |
| `UInteractionComponent` | Interaction through the `IInteractable` interface |
| `UPistolComponent` | Pistol logic only: ammo, fire rate, reload, equip/holster |

Keep these decisions:

- `UPistolComponent` owns no mesh and plays no animations. It broadcasts `OnFired`, `OnDryFire`,
  `OnReloadStarted`, `OnReloadFinished`, `OnEquipped` and `OnHolstered`, and the AnimBP listens.
- The visible gun is `PistolMesh` on the character, using `Content/BP/Pistol/SK_Pistol`. It has a `Muzzle` socket on the `slide` bone.
- `bCanFire` is false by default. Shooting stays locked until the story unlocks it.
- The pistol and flashlight share the same `UAimOffsetComponent`.
- `UAimOffsetComponent` does the gameplay aiming. The animation pack's aim offset only poses the hands. They work together.
- `UFlashlightComponent` attaches its spotlight in `OnRegister()`, not the constructor, because constructor
  attachment corrupted the Blueprint before.

## Known leftovers

- `BP_BodycamCharacter_OLD` is a leftover from the flashlight refactor and needs cleanup later
- Test doors: `BP_GeminiCinematicDoor`, `BP_SampleDoor`, `BP_TestAnimatedDoor`. The `Testing` level (`Content/Saves/Testing`)
  uses `BP_GeminiCinematicDoor` and `BP_TestAnimatedDoor`.

## Later

- Flashlight light cookie and volumetric beam
- Re-tune the `UBodycamShakeComponent` defaults
- `APolicemanCharacter` and `AKidCharacter`
- Cutscene pipeline, inventory, save system, HUD

## Git

- Repo: https://github.com/safakaydn/BodycamHorrorGame (Git LFS is on)
- Feature branches such as `feature/...`, `refactor/...`, `upgrade/...`
- Commit messages: a short title, then a few lines on what changed and why
