# Handoff: femboy Origins add-on (Minecraft 1.20.1 Forge)

Updated 2026-12-11, 20:55. Replaces the 19:53 handoff. Every statement is marked by source:
- **[user]**: the user told us.
- **[read]**: read from installed files, logs or jar bytecode.
- **[assumed]**: inference, not checked.
- **[untested]**: written but not seen working in-game.

Nothing counts as working in-game unless it says **[user]**.

## What the user wants

- **[user]** A custom origin for the Origins mod, themed around a femboy character.
- **[user]** Plays solo, says they are bad at the game, so balance can be loose. Born in Chaos is installed, so mobs are harder than vanilla.
- **[user]** Picky about ideas. Wants ideas discussed and approved before they are built. Gives short messages.
- **[user]** At most 2 activatable abilities: Blow a Kiss (primary key) and Cuddle (secondary key). Everything else is passive.
- **[user]** Rejected ideas: Cheer on pets, Puppy Eyes, Glomp, any tank ability ("Main Character / Center Stage"), and Red Panda-style AoE freeze.
- **[user]** Mobs spotting you from farther away is a passive, not an ability.
- **[user]** Cuddle must be an actual cuddle: the mob is held in your arms, **never mounted and never placed on your head**.
- **[user]** Approved numbers: Soft Hands -20%, Fragile +15%, height 75%.
- **[user]** The origin has no final name yet. The placeholder "Femboy" lives in `assets/femboyorigins/lang/en_us.json`.
- **[user]** Their global instructions set a persona called Wrench. These load automatically from `~\.claude\CLAUDE.md`. Key rules:
  - every reply starts with a `W:` line;
  - never invent build data;
  - never call something working unless the user reported it;
  - at most one question per reply.

## Environment [read]

- Instance: `C:\Users\red20\AppData\Roaming\.minecraft\instances\e1e7c0eccc3a4796a6b67f9aa3d657e9`. Launcher: SKLauncher.
- Source project: `<instance>\mod-projects\femboy-origin`. It is deliberately outside `mods`.
- Installed jar: `<instance>\mods\femboy-origin-0.1.0.jar`, built from the source project. Last build: 20:54:20, 28,557 bytes, 79 entries.
- This handoff and `MODS_ORGANIZED.md` live in `<instance>\mods`. Forge ignores non-jar files there.
- Minecraft 1.20.1, Forge 47.4.29, game runs on Java 17.
- JDKs: 17 and 25 under `C:\Program Files\Eclipse Adoptium`. `javap` is useful for reading mod classes. No Gradle on PATH.
- Mods that matter:
  - Origins `1.20.1-1.10.0.5`. It is a Forge port that bundles Apoli `2.9.0.4` and Calio `1.11.0.2` as jar-in-jar under `META-INF/jarjar/`.
  - Pehkui 3.8.2.
  - CustomPlayerModels (CPM) 0.6.27a.
  - MedievalOriginsRevival 6.4.1, which bundles Apugli.
  - Born in Chaos 1.7.5.
  - GeckoLib 4.8.3.
- Not installed: PlayerAnimator, Emotecraft, Better Combat.
- `<instance>\mods-disabled\` holds TooManyOrigins. **[user]** It crashed Create New World.
- Reference only, not installed: `C:\Users\red20\Downloads\origins-plus-plus-2.4-forge.jar` (Origins++ 2.4, 117 origins, targets Minecraft `[1.19.2,)`). The user approved borrowing ideas from it, not copying it.
- Logs: `<instance>\logs\latest.log` and `debug.log`. Crashes go to `<instance>\crash-reports`.

## Build and install rules [read]

- `mods.toml` must keep `modLoader="lowcodefml"`. With `javafml` and no code, Forge refused to start.
- Jar entry names must use forward slashes. `Compress-Archive` writes backslashes and breaks the jar. Build with `System.IO.Compression.ZipArchive`:
  1. Write `META-INF/MANIFEST.MF` containing `Manifest-Version: 1.0\n\n`.
  2. Add every file under the source project, named by its relative path with `\` replaced by `/`.
  3. Stage the jar in a temp path, then `Copy-Item` it over the installed jar.
- Source files are UTF-8 without BOM, with LF line endings. **Every `.mcfunction` must end with a newline.** Appending to a file without one glued two commands onto one line once (`kiss_hit`, caught and fixed).
- Never put non-pack files inside the source project: the build packs everything under it.
- Before overwriting the jar, check that no `java`/`javaw` process has `forge` or `--gameDir` in its command line. SKLauncher alone running is fine. The game must be restarted after every rebuild.
- Pre-build checks used every time:
  - every JSON file parses;
  - no BOM and no CR in any file;
  - every `femboyorigins:<id>` reference resolves to a function, power, predicate or tag;
  - no glued `...execute` lines.

## Project layout (namespace `femboyorigins`, origin id `femboy`)

- `META-INF/mods.toml`: deps forge `[47.1,)`, minecraft `[1.20.1]`, origins `*`, pehkui `*`.
- `pack.mcmeta`: pack_format 15.
- `data/origins/origin_layers/origin.json`: adds `femboyorigins:femboy`.
- `data/minecraft/tags/functions/load.json`: runs `femboyorigins:load`.
- `data/femboyorigins/origins/femboy.json`: icon pink_tulip, impact 2, order 20, 15 powers.
- `data/femboyorigins/powers/*.json`: 15 power files.
- `data/femboyorigins/functions/*.mcfunction`: 49 functions.
- `data/femboyorigins/predicates/`: `has_unluck`, `is_baby`.
- `data/femboyorigins/tags/entity_types/`: `not_charmable`, `ray_ignore`, `too_big_to_lift`, `hug_tameable`, `hug_tameable_mount`.
- `data/femboyorigins/tags/blocks/ray_passable.json`.
- `assets/femboyorigins/lang/en_us.json`.

## Shared mechanics

- **Ray.** Kiss and Cuddle use a plain-command ray built from functions: steps of 0.5 blocks, up to 40 steps for Kiss (about 20 blocks) and 5 steps for Cuddle (about 2.5 blocks). It stops at blocks not in `ray_passable` and skips entities in `ray_ignore`. Apoli's raycast was dropped earlier because it did nothing visible.
- **Tags.**
  - `fbo_caster`: the casting player, only while the cast runs.
  - `fbo_hugging`: the player during a hug.
  - `fbo_hugged`: the hugged mob.
  - `fbo_lifted`: a hugged mob that is held in your arms.
  - `fbo_stunned`: a mob we set `NoAI:1b` on.
  - `fbo_kiss_anim`: the player while the kiss pose is playing.
  - `fbo_refund_kiss` / `fbo_refund_cuddle`: a refund is pending for that ability.
- **Bad Luck (`minecraft:unluck`) on a mob** has two jobs:
  - It is the marker that `harmless_to_you` checks: attackers with it cannot damage the player.
  - It sets how long charm and stun last: kiss 5 s, hug 7 s.
  - On villagers only, it is the gift cooldown: 600 s, checked with the `has_unluck` predicate, not NBT.
- **Team `fbo_charm`.**
  - `load` creates it with `collisionRule never`.
  - Charmed and hugged mobs join it together with the player, so vanilla mobs stop targeting the player.
  - `upkeep` removes mobs from it once their Bad Luck ends.
  - The player stays on the team permanently.
- **`upkeep`.** A hidden power running every 10 ticks. It clears a stale `fbo_caster`, unstuns mobs whose Bad Luck has ended, drops expired mobs from the team, and ends a hug whose mob is gone.
- **Cooldown refund.** `resource set @s femboyorigins:<power> 0` makes a cooldown power ready again. It runs 1 tick later from `refund.mcfunction`, because Apoli sets the cooldown *after* the action runs.
- **Animations.** CPM's server command `cpm animate @s fbo_kiss|fbo_hug 1|0`, isolated in the `anim_*` functions so a failure there can't break the abilities. **[user]** has to create two Custom Gesture animations named exactly `fbo_kiss` (loop off) and `fbo_hug` (loop on) in the Temmie model, with "Command Activated Animation" ticked. Not confirmed done.

## Powers: current state

All numbers are uncalibrated unless the user approved them.

| Power | What it does now | State |
|---|---|---|
| blow_a_kiss | Primary key, cooldown 300 ticks. Ray hits: **hostile** mob gets charmed 5 s (Bad Luck, Weakness 10, Glowing, joins `fbo_charm`). **Tamed pet** gets Instant Health. **Animal** gets `InLove 600`. **Villager**: adult with a job gives a Hero-of-the-Village gift once per 10 min; nitwit, unemployed, baby or on cooldown gets a message instead. **Immune target** (`not_charmable` except villagers) or **miss**: message and cooldown refund. Plays the `fbo_kiss` CPM pose. | **[untested]** for the current version |
| cuddle | Secondary key, cooldown 600 ticks. **Wild wolf, cat or parrot** gets tamed (UUID copied into `Owner`). **Horse, donkey, mule or llama** gets tamed plus `Tame:1b`. **Pets, villagers and animals** get Regeneration II for 4 s. **Hostile** mob, 7 s: Bad Luck, Slowness 10, Weakness 10, Glowing, `NoAI` (only if it wasn't NoAI already), joins `fbo_charm`. Unless it's in `too_big_to_lift`, it is held: teleported every tick to 0.75 blocks in front of the chest, feet +0.3, pitch ignored, facing the player's eyes, and only into open blocks. Damage: 1 `player_attack` per second ×4, credited to the player. Set down in front at 81 ticks; the stun lasts until 7 s. **Immune target** or **miss**: message and refund. Plays the `fbo_hug` pose. | **[untested]** |
| hug_squeeze (hidden) | While `fbo_hugging`: swing arm and `origins:heal 1` every 20 ticks. | **[untested]** Relies on an `origins:command` condition that has never been confirmed. If the arm doesn't swing, the heal doesn't fire either. |
| harmless_to_you (hidden) | `origins:invulnerability` when the attacker has Bad Luck. Cancels the hit fully, including knockback. | **[untested]**. Unknown whether a skeleton's arrows count as coming from the skeleton. |
| upkeep (hidden) | See shared mechanics. | **[untested]** |
| short | Pehkui height and width 0.75, re-applied every 50 ticks. | **[user]** height change worked earlier |
| allure | `pehkui:visibility` 2. **[read]** Pehkui patches mob targeting and follow-distance code with this scale. | **[untested]** |
| soft_hands | Attack damage `multiply_total -0.2`. | **[untested]** `/attribute @s minecraft:generic.attack_damage get` should show about 0.8 |
| fragile | Damage taken `multiply_base +0.15`. | **[untested]** |
| picky_eater | Meat food −15% (tag `origins:meat` or the `apoli:meat` condition). | **[untested]** |
| sweet_tooth | Cookie, pumpkin pie, honey bottle, sweet berries, glow berries, melon slice, apple: food `+2` and saturation `+0.6`, both added flat (numbers taken from Origins++). | **[untested]** |
| light_on_his_feet | Fall damage `multiply_base -0.5`, condition `origins:name "fall"`. | **[read]** loads without error in the 20:24 log |
| fight_or_flight | Speed II for 3 s when an attacker hurts you, cooldown 100 ticks. | **[untested]** |
| fit_check | Full leather armor: +3 armor and +5% speed. | **[untested]** |
| everybodys_favorite | Hero of the Village **V** (amplifier 4) plus Luck I, refreshed every 100 ticks. | **[user]** earlier Hero I worked but showed in the inventory. That listing is probably vanilla; data can't hide it. **[assumed]** |

## Verified facts about this Apoli build [read from bytecode in the installed jars]

- Damage conditions: `constant`, `and`, `or`, `amount`, `name`, `fire`, `projectile`, `attacker` (optional `entity_condition`), `bypasses_armor`, `explosive`, `from_falling`, `unblockable`, `out_of_world`. There is no `in_tag`.
- Bientity actions: `and`, `chance`, `if_else`, `if_else_list`, `choice`, `delay`, `nothing`, `invert`, `actor_action`, `target_action`, `mount`, `set_in_love`, `tame`, `add_velocity`, `damage`.
- Entity actions include `heal`, `swing_hand`, `and`.
- `modify_damage_taken` accepts `damage_condition`, `bientity_condition`, `self_action`, `attacker_action`, `bientity_action`, `apply_armor_condition`, `damage_armor_condition`.
- Active cooldown powers run `canUse`, then `execute` (the action), then `use` (sets the cooldown). That ordering is why the refund waits a tick.
- `/resource set` on a cooldown power sets the *remaining* ticks, so `0` means ready.
- Pehkui registers the selector options `scale_nbt`, `scale_type` and `scale`.
- `origins:invulnerability` with `damage_condition` is used by Origins' own `fall_immunity`. Its `more_kinetic_damage` uses `name "fall"` with `multiply_base`.
- A power that fails to parse only removes itself. The log line is "Removed N missing powers from femboyorigins:femboy".
- Many Medieval Origins powers fail because optional mods are missing. That is not this project's problem.

## Last play session (log 20:24 to 20:48, on the 20:21 build)

- **[read]** For the first time, every femboy power loaded: no errors, no removed powers, no function, tag or predicate load errors.
- **[read]** Events: traded with a villager (What a Deal!), killed by an Iron Golem at 20:37, killed a hostile mob, and a zombie killed a Cleric villager.
- **[read]** The log also has `Received unknown attacker` ×8 (an Apoli client warning), a QuickSkin/CPM skin NPE at world load, and Embeddium taint from QuickSkin. None of these come from this mod.
- **[user]** Cuddle-stunning a mob next to an iron golem lets the golem maul it. The user called the class "op" with a golem. I recommended keeping it; no decision was asked for.
- **[user]** The golem death was self-inflicted: the user punched the golem, then tried to hug it, then kissed it from too close. Golems are immune to both abilities on purpose. The cooldown was wasted silently, which the 20:54 build fixes with an immune-target message and refund.
- The log can't show action-bar text or failed commands inside functions. **No in-game feedback yet** on: whether the hug holds the mob, the charm stopping a chase, taming, the CPM poses, the squeeze heal, gifts, refunds, Sweet Tooth, Hero V or Luck.

## Open items

1. **Pending question to the user:** should Blow a Kiss calm *angry* neutral mobs (golems, wolves, endermen, piglins, bees, llamas) by clearing `AngerTime` and `AngryAt`? Golems would stay immune to charm and hug. Not built.
2. Get play-test feedback on everything marked **[untested]**. Highest priority: whether the hug holds the mob, the squeeze heal and arm swing, taming, and whether Born in Chaos mobs respect the team (ignoring the player while charmed).
3. If a held mob looks wrong in the arms, add its id to `too_big_to_lift`. Born in Chaos mob ids are unknown.
4. `hug_squeeze` arm swinging may fight the CPM `fbo_hug` pose. Remove the swing if it does.
5. The `fbo_kiss` pose resets after 30 ticks. That's a guess; adjust from what the user sees.
6. Possible nerf, only if the user asks: make held mobs immune to iron golem hits.
7. Name the origin, and replace "Placeholder description" in the lang file and "(placeholder name)" in `mods.toml` and `pack.mcmeta`.
8. Hero of the Village and Luck show in the inventory screen. No known data-only fix.
9. Known edge: if the player loses the origin mid-stun, `upkeep` stops running and a stunned mob can stay `NoAI`. Rare, not handled.

## Suggested checks

- `/function femboyorigins:kiss_cast` while looking at a mob. Hearts and action-bar text mean the functions run.
- `/cpm animate @s fbo_kiss 1`. If the pose plays, CPM works.
- `/attribute @s minecraft:generic.attack_damage get` should be about 0.8.
- Cuddle a zombie and walk; then cuddle one with your back to a wall; then cuddle a wild wolf.
- Kiss empty air: "floated away" and the cooldown should be ready again.
- Kiss a farmer twice: a gift, then "Already gave you a gift. Try again later".
- After every launch, grep `latest.log` for `femboy` and `Error loading power`.
