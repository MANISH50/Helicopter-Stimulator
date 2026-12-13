# RotorCadet project memory

This repo holds **RotorCadet Heli Academy**, a beginner-friendly Android helicopter sim. The game is at the repository root.
- Godot 4.3, GDScript, Mobile renderer.
- Realistic physics with beginner help.
- Real art (CC0 textures plus our own Blender models) delivered in cloud packs.

It moved here from `MANISH50/SecretVaultApp` (`Games/RotorCadet`), where its sister game **SkyCadet** still lives. Some files are forked from SkyCadet v4.13; HANDOFF lists them.

Read these before starting work:
- `HANDOFF.md`: where everything is, the art pipeline, local commands and gotchas.
- `README.md`: what each version does.

## Working rules
- **Branches:** develop on a feature branch, then merge to `main`. Open a PR only when asked.
- **Commit messages:** end every one with the attribution lines that the session supplies. Never put model names anywhere else: not in code, comments, docs or other commits.
- **Privacy:** keep the owner's personal details (email and so on) out of code, commits and external requests.
- **Definition of done:** a change is finished only when all four hold:
  1. the unit tests pass;
  2. the play-through harness runs pass;
  3. README/HANDOFF are updated;
  4. it is committed and pushed, and the GitHub Actions run is green.

  Give the user the Actions run link. It carries the APK.
- **Ask first:** the user likes to approve big changes. When asked to "test independently", use subagents to test and report first; fix only after the user says yes.

## Art and packs
- **Art sources:** art is CC0 or our own (Blender scripts in `tools/blender/`). Every third-party file is listed in `assets/sources.json`.
- **Delivery:** art ships in packs on this repo's GitHub Releases, never in the APK. Debug builds read `rotorcadet-packs-dev`; Play builds will read `rotorcadet-packs`.
- **Packs carry no code.**
- **Shipping changed art:** raise `"version"` in `dlc/<id>/pack.json`.
- **Full unlock:** product `full_rotor`.

## Build and delivery (CI)
The workflow is `.github/workflows/rotorcadet-android.yml`. Its jobs run in this order:
1. `sources`: CC0 mirror on the `rotorcadet-sources` release.
2. `art`: terrain bake, Standard and HD packs, pack check, and a render check, whose screenshots go to the `rotorcadet-ci-shots` release.
3. `test`.
4. `publish-packs` and `android`: the APK artifact is **RotorCadet-debug-apk**.

Artifacts can't be downloaded inside a cloud session: send the user the run page link instead. Release files can be downloaded.

## Roadmap
Agreed milestones; check in with the user after each one.
- **M1 Look test:** done.
  - renderer and quality levels;
  - the Training Field;
  - the Sparrow and its cockpit;
  - Easy hover;
  - the Core art pack in the cloud, and Downloads.
- **M2 Flight school:**
  - the full flight model, the HUD and the coach;
  - lessons H1–H9 and missions T1–T2;
  - the City pack (C1–C3);
  - Full gating and the logbook.
- **M3 Rescue:**
  - the Kestrel;
  - hoist and sling;
  - the AFCS coupled approach;
  - the Mountain pack;
  - lessons H12–H15.
- **M4 Fire and offshore:**
  - bucket and fire (Wildfire pack);
  - the Heron;
  - the Offshore pack: waves, rig and ship (O1–O3, H16);
  - lessons H10–H11;
  - weather;
  - challenges and the daily challenge.
- **M5 Release:**
  - Play AAB, with packs promoted to stable;
  - the pre-launch report;
  - a QA round by subagents;
  - tuning.

Open items:
- the hangar roof reads like a drum from some angles.

Add new plans here as they are agreed with the user.
