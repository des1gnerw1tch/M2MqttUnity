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
- [ ] [You] Close the Unity Editor (keep it closed until commit 2 is committed)

## Commit 1: Remove stray Rider files
- [ ] [Agent] `git rm -r Assets/M2MqttUnity/Examples/Scripts/.idea`
- [ ] [Agent] Stage and show summary
- [ ] [You] Approve commit
- [ ] [Agent] Commit

## Commit 2: Restructure into a UPM package
- [ ] [Agent] `git mv` `Assets/M2Mqtt` (+ .meta) → `Runtime/M2Mqtt`
- [ ] [Agent] `git mv` `Assets/M2MqttUnity/Scripts` (+ .meta) → `Runtime/M2MqttUnity`
- [ ] [Agent] `git mv` Examples `Scenes`/`Scripts` (+ .meta) → `Samples~/SampleScenes`
- [ ] [Agent] Remove the empty `Assets/M2MqttUnity` and `Examples` folders and their .meta files
- [ ] [Agent] Add `package.json` (with "Sample scenes" sample entry)
- [ ] [Agent] Add `LICENSE.md` (UTF-8 copy of root LICENSE.txt)
- [ ] [Agent] Add `CHANGELOG.md`
- [ ] [Agent] Add package `README.md` (origin, M2Mqtt = Paho source, wrapper, install, samples tested status, per-project settings)
- [ ] [Agent] Update root `README.md` with an install section
- [ ] [Agent] Add `Assets/Samples/` to `.gitignore`
- [ ] [Agent] Document the sample editing workflow in `CONTRIBUTING.md`
- [ ] [Agent] Stage, check `git status` (renames, no new .meta files), show summary
- [ ] [You] Approve commit
- [ ] [Agent] Commit
- [ ] [You] Verification 1: open in Unity 6.3, no compile errors, package and sample shown in Package Manager

## Commit 3: Runtime assembly definition
- [ ] [Agent] Explain why the asmdef is needed
- [ ] [You] Approve the approach
- [ ] [Agent] Add `Runtime/M2MqttUnity.asmdef` (with SSL versionDefine)
- [ ] [Agent] Stage and show summary
- [ ] [You] Approve commit
- [ ] [Agent] Commit
- [ ] [You] Verification 2: compiles, `#if SSL` code active

## Final verification
- [ ] [You] Verification 3: import sample, `M2MqttUnity_Test` has no missing scripts, publish/receive works against `test.mosquitto.org:1883`
- [ ] [You or Agent] Push branch
- [ ] [You] Verification 4: clean Unity 6 project installs the package by Git URL and imports the sample
