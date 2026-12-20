# Tasks: Convert to UPM package

See [convert-to-upm-package.md](convert-to-upm-package.md) for the full plan.
[You] = manual step by the user. [Agent] = done by Claude. Every commit is staged by the agent, then waits for the user's approval.

## Setup: plan files
- [x] [Agent] Copy plan to `plans/convert-to-upm-package.md`
- [x] [Agent] Create this tasks file
- [x] [Agent] Stage the plan files
- [x] [You] Approve commit "Add UPM package conversion plan"
- [x] [Agent] Commit

## Step 0
- [x] [You] Close the Unity Editor (keep it closed until commit 1 is committed)

## Commit 1: Restructure into a UPM package
- [x] [Agent] `git mv` `Assets/M2Mqtt` (+ .meta) → `Runtime/M2Mqtt`
- [x] [Agent] `git mv` `Assets/M2MqttUnity/Scripts` (+ .meta) → `Runtime/M2MqttUnity`
- [x] [Agent] `git mv` Examples `Scenes`/`Scripts` (+ .meta) → `Samples~/SampleScenes`
- [x] [Agent] Remove the empty `Assets/M2MqttUnity` and `Examples` folders and their .meta files
- [x] [Agent] Add `package.json` (with "Sample scenes" sample entry)
- [x] [Agent] Add `LICENSE.md` (UTF-8 copy of root LICENSE.txt)
- [x] [Agent] Add `CHANGELOG.md`
- [x] [Agent] Add package `README.md` (origin, M2Mqtt = Paho source, wrapper, install, samples tested status, per-project settings)
- [x] [Agent] Update root `README.md` with an install section
- [x] [Agent] Add `Assets/Samples/` to `.gitignore`
- [x] [Agent] Document the sample editing workflow in `CONTRIBUTING.md`
- [x] [Agent] Add `.meta` files for the new package files
- [x] [Agent] Include Unity's `packages-lock.json` change
- [x] [Agent] Stage, check `git status` (renames, no new .meta files), show summary
- [x] [You] Approve commit
- [x] [Agent] Commit
- [ ] [You] Verification 1: open in Unity 6.3, no compile errors (sample not imported yet), package and sample shown in Package Manager

## Commit 2: Runtime assembly definition
- [x] [Agent] Explain why the asmdef is needed
- [x] [You] Approve the approach
- [x] [Agent] Add `Runtime/M2MqttUnity.asmdef` (with SSL versionDefine)
- [x] [Agent] Stage and show summary
- [ ] [You] Approve commit
- [ ] [Agent] Commit
- [ ] [You] Verification 2: compiles, `#if SSL` code active

## Final verification
- [ ] [You] Verification 3: import sample, `M2MqttUnity_Test` has no missing scripts, publish/receive works against `test.mosquitto.org:1883`
- [ ] [You or Agent] Push branch
- [ ] [You] Verification 4: clean Unity 6 project installs the package by Git URL and imports the sample
