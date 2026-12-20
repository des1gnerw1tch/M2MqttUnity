# M2MQTT for Unity

An MQTT client for Unity, packaged for the Unity Package Manager (UPM).

## Origin

This package is a fork of [gpvigano/M2MqttUnity](https://github.com/gpvigano/M2MqttUnity). The fork:

1. upgraded the project from Unity 2017.1.0f3 to Unity 6000.3.9f1 (Unity 6.3 LTS),
2. was tested against an MQTT broker using the `M2MqttUnity_Test` scene,
3. was then repackaged as a UPM package so other Unity projects can use it.

## What's inside

| Folder | Contents |
|---|---|
| `Runtime/M2Mqtt` | The source of the [Eclipse Paho M2Mqtt](https://github.com/eclipse/paho.mqtt.m2mqtt) .NET MQTT client, as included in gpvigano's repository. It has small changes by gpvigano, mostly preprocessor directives so it compiles on Unity platforms such as UWP/HoloLens. Licensed under EPL 1.0 / EDL 1.0 (see the license files in that folder). |
| `Runtime/M2MqttUnity` | A small MonoBehaviour wrapper around M2Mqtt. `M2MqttUnityClient` connects and disconnects using coroutines, and passes received messages from M2Mqtt's background thread to Unity's main thread. Licensed under MIT (see `LICENSE.md`). |
| `Samples~/SampleScenes` | Optional example scenes. Import them from the Package Manager (see below). |

## Installation

In your project, open **Window → Package Manager**, click **+ → Install package from git URL…**, and enter:

```
https://github.com/des1gnerw1tch/M2MqttUnity.git?path=/Packages/com.des1gnerw1tch.m2mqttunity#v1.0.0
```

Or add it to your project's `Packages/manifest.json`:

```json
"com.des1gnerw1tch.m2mqttunity": "https://github.com/des1gnerw1tch/M2MqttUnity.git?path=/Packages/com.des1gnerw1tch.m2mqttunity#v1.0.0"
```

Change the `#v1.0.0` tag to choose a different version, or use a branch name.

Requires Unity 6000.0 or newer.

## Usage

Create a script that subclasses `M2MqttUnity.M2MqttUnityClient` and override its virtual methods, such as `SubscribeTopics`, `UnsubscribeTopics`, `DecodeMessage`, `OnConnected` and `OnConnectionFailed`. Add the script to a GameObject, set the broker address and port in the Inspector, and call `Connect()`, or enable **Auto Connect** to connect on start.

See `M2MqttUnityTest.cs` in the sample for a complete example.

## Samples

**Sample scenes** contains:

- `M2MqttUnity_Test`: a UI for connecting to a broker and testing publish/subscribe. **Tested** with this package.
- `M2MqttUnity_TestXR`: the same scene adapted for VR/AR/MR. **Not tested** with this package.

To import it, select this package in the Package Manager, open the **Samples** tab, and click **Import**.

The sample requires **uGUI** (`com.unity.ugui`). Most projects include it already. If yours doesn't, install it from the Package Manager before importing the sample, or you'll get compile errors.

### Working on the sample scenes
For maintainers of this package. The sample scenes are kept in `Samples~/SampleScenes`, which Unity ignores (folders ending in `~` are never imported). To edit them:

1. Open the [M2MqttUnity repository](https://github.com/des1gnerw1tch/M2MqttUnity) as a project in Unity. It embeds this package in `Packages/com.des1gnerw1tch.m2mqttunity`.
2. In **Window → Package Manager**, select **M2MQTT for Unity**, open the **Samples** tab, and click **Import** next to **Sample scenes**.
   The files are copied to `Assets/Samples/M2MQTT for Unity/<version>/Sample scenes/`.
   That folder is git-ignored, so edits there are not committed.
3. Edit and test the sample there.
4. Copy your changes back into the package, including `.meta` files, then commit them. From the repository root:

   ```sh
   rsync -a --delete "Assets/Samples/M2MQTT for Unity/<version>/Sample scenes/" Packages/com.des1gnerw1tch.m2mqttunity/Samples~/SampleScenes/
   ```

The `.meta` files (and their GUIDs) are copied in both directions, so scene references to the sample scripts stay intact.

## Project settings

Some settings belong to the project and can't be shipped in a package. Set these in each project that uses this package:

- **Player Settings → Resolution and Presentation → Run in Background**: enabled, so the client keeps receiving messages while the app isn't focused.
- **Universal Windows Platform**: under **Publishing Settings → Capabilities**, enable **InternetClient**.

## License

- `Runtime/M2MqttUnity` and the samples: MIT, see [LICENSE.md](LICENSE.md).
- `Runtime/M2Mqtt`: Eclipse Public License 1.0 / Eclipse Distribution License 1.0, see `Runtime/M2Mqtt/epl-v10.txt` and `Runtime/M2Mqtt/edl-v10.txt`.
