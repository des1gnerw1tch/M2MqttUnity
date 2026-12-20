# Plan: Turn M2MqttUnity into a UPM package installable from a Git URL

## Context
This fork of [gpvigano/M2MqttUnity](https://github.com/gpvigano/M2MqttUnity) is a plain Unity project. The Unity version was already upgraded from 2017.1.0f3 to 6000.3.9f1 in commit 5e457e5, and a connection to a broker was tested. The MQTT library lives in `Assets/M2Mqtt` and the MonoBehaviour wrapper in `Assets/M2MqttUnity/Scripts`. The goal is to reuse it in other projects (such as the robot simulator) through Unity Package Manager:
```
"com.des1gnerw1tch.m2mqttunity": "https://github.com/des1gnerw1tch/M2MqttUnity.git?path=/Packages/com.des1gnerw1tch.m2mqttunity#v1.0.0"
```
Decisions:
- Package ID `com.des1gnerw1tch.m2mqttunity`, minimum Unity version `6000.0`.
- The runtime has no package dependencies.
- The example scenes ship as an optional sample named **"Sample scenes"** in `Samples~`. Its need for uGUI is only documented.
- SSL is always on, through the runtime asmdef (commit 2).
- The sample is edited by importing it into this project through Package Manager, then syncing the changes back to `Samples~`.

## Target layout
```
Packages/com.des1gnerw1tch.m2mqttunity/
├── package.json
├── README.md
├── CHANGELOG.md
├── LICENSE.md           UTF-8 copy of root LICENSE.txt (MIT, © 2018 Giovanni Paolo Vigano', covers the wrapper)
├── Runtime/
│   ├── M2MqttUnity.asmdef          (commit 2)
│   ├── M2Mqtt/          ← Assets/M2Mqtt (its EPL/EDL license files come along)
│   └── M2MqttUnity/     ← Assets/M2MqttUnity/Scripts
└── Samples~/
    └── SampleScenes/    ← Assets/M2MqttUnity/Examples/{Scenes,Scripts}
```

## Commits (on branch `upgrade-unity-6.3`)
Labels: **[You]** means a manual step done by you in Unity or GitHub. **[Agent]** means a step done by Claude in the repo (file edits, `git mv`/`git rm`, staging).

**Commit rule:** for every commit, the agent stages the changes, shows `git status` and a summary of the staged diff, then **stops and waits for your approval** before running `git commit`. "Commit N" below means: staged by [Agent], approved by [You], then committed by [Agent].

### Setup: plan files [Agent]
- Copy this plan to `plans/convert-to-upm-package.md` in the repo.
- Create `plans/convert-to-upm-package-tasks.md`: a checklist (`- [ ]`) of every step below, each labeled [You] or [Agent], ticked off as work progresses.
- Stage both files as their own commit ("Add UPM package conversion plan"), then wait for approval as for every commit.

**[You] Step 0:** close the Unity Editor before commit 1, and keep it closed until commit 1 is committed (the file moves are the risky part; after that you can open Unity for verification step 1). Then tell the agent to go ahead.

### Commit 1: Restructure into a UPM package [Agent]
All of the following are agent steps, finishing with the commit.
1. **Move the files with `git mv`, always keeping each file and folder together with its `.meta`**, so GUIDs are preserved and the scenes keep their script references. Then remove the empty `Assets/M2MqttUnity` and `Examples` folders and their `.meta` files.
2. **Add `package.json`** with name, `"version": "1.0.0"`, `"displayName": "M2MQTT for Unity"`, a description, `"unity": "6000.0"`, `"license": "MIT"`, author des1gnerw1tch, and:
   ```json
   "samples": [{
     "displayName": "Sample scenes",
     "description": "UI scenes for connecting to a broker and testing publish/subscribe. Requires uGUI (com.unity.ugui).",
     "path": "Samples~/SampleScenes"
   }]
   ```
3. **Add `LICENSE.md`**, a copy of root `LICENSE.txt` re-encoded from Latin-1 to UTF-8 so the "ò" in Viganò displays correctly.
4. **Add `CHANGELOG.md`** with a 1.0.0 entry: forked, upgraded to Unity 6.3, packaged for UPM.
5. **Add the package's `README.md`**, covering:
   - **Origin:** a fork of [gpvigano/M2MqttUnity](https://github.com/gpvigano/M2MqttUnity). The project was upgraded from Unity 2017.1.0f3 to 6000.3.9f1, tested against a broker, then packaged for UPM so other projects can use it.
   - **`Runtime/M2Mqtt`:** the source of the Eclipse Paho M2Mqtt .NET client ([eclipse/paho.mqtt.m2mqtt](https://github.com/eclipse/paho.mqtt.m2mqtt)), as included in gpvigano's repo, with his small changes (preprocessor directives for Unity platforms such as UWP/HoloLens). EPL/EDL licensed.
   - **`Runtime/M2MqttUnity`:** a small MonoBehaviour wrapper (`M2MqttUnityClient`) that manages connecting and disconnecting through coroutines, and passes received messages to the main thread. You subclass it and override `SubscribeTopics`, `DecodeMessage` and the other hooks.
   - **Install** with the Git URL above.
   - **Samples:** "Sample scenes" requires uGUI. `M2MqttUnity_Test` has been tested; `M2MqttUnity_TestXR` has not.
   - **Per-project settings** that each consuming project still has to set: Run in Background, and the UWP InternetClient capability.
6. **Update the root `README.md`** with a short "Install via Package Manager" section that points to the package's README.
7. **Set up the sample editing workflow:**
   - Add `Assets/Samples/` to `.gitignore`.
   - Document in `CONTRIBUTING.md` how to edit the sample: open this project, choose **Package Manager → M2MQTT for Unity → Samples → Import**, edit under `Assets/Samples/M2MQTT for Unity/<ver>/Sample scenes/`, then copy back with
     `rsync -a --delete "Assets/Samples/M2MQTT for Unity/<ver>/Sample scenes/" Packages/com.des1gnerw1tch.m2mqttunity/Samples~/SampleScenes/`

8. **Add `.meta` files for the new package files** (`Runtime/`, `package.json`, `README.md`, `CHANGELOG.md`, `LICENSE.md`). A package installed from Git is read-only, and Unity ignores any file in it that has no `.meta`.
9. **Include the `Packages/packages-lock.json` change** that Unity writes once it detects the embedded package.

This project still has `SSL` in its Player Settings. However, the package's scripts are **not compiled at all** until commit 2 adds the asmdef, so an imported sample shows `uPLibrary`/`M2MqttUnityClient` not found errors at this point. That's expected.

### Commit 2: Add runtime assembly definition. **Pause and explain why before implementing.**
- **[Agent]** Explain the reasons for the asmdef. **[You]** Approve before continuing.
- **[Agent]** Create the file and commit it:
- Add `Runtime/M2MqttUnity.asmdef` with `"name": "M2MqttUnity"`, `"autoReferenced": true`, and `"versionDefines": [{ "name": "Unity", "expression": "6000.0", "define": "SSL" }]`.
- The sample gets no asmdef. Once imported, it compiles into `Assembly-CSharp`, which automatically references this assembly and uGUI.

### Out of scope / unchanged
- `Packages/manifest.json`: uGUI stays because the imported sample needs it here.
- `Assets/WSATestCertificate.pfx`, `Documentation/`, `images/`, and root repo files.

## Verification (all [You]: needs the Unity Editor, unless marked otherwise)
1. **After commit 1:** open in Unity 6.3. There should be no compile errors (don't import the sample until commit 2), and Package Manager should show "M2MQTT for Unity 1.0.0" with an importable "Sample scenes".
2. **After commit 2:** check compiling again, and that `#if SSL` code is active inside the package's assembly.
3. **Import the sample and open `M2MqttUnity_Test`.** The `M2MqttUnityTest` component should not be "Missing Script". In Play mode, connect to `test.mosquitto.org:1883` and test publishing and receiving.
4. **Test a clean consumer.** Push the branch first (**[You]**, or ask the agent to do it). In a new empty Unity 6 project, add the package by Git URL from the pushed branch. It should compile with no setup, and importing the sample should work.
5. **[Agent] Run `git status` after each commit** and confirm that moves show as renames, with no regenerated `.meta` files.
