# Note: the runtime asmdef and the `SSL` define

This note explains two decisions in the UPM package:

1. why the package has an assembly definition file, `Runtime/M2MqttUnity.asmdef`;
2. why that file always defines the `SSL` symbol.

File: [`Packages/com.des1gnerw1tch.m2mqttunity/Runtime/M2MqttUnity.asmdef`](../Packages/com.des1gnerw1tch.m2mqttunity/Runtime/M2MqttUnity.asmdef)

```json
{
    "name": "M2MqttUnity",
    "autoReferenced": true,
    "versionDefines": [
        { "name": "Unity", "expression": "6000.0", "define": "SSL" }
    ]
}
```

## 1. Why the package needs an asmdef

### The problem it solves

Unity compiles C# scripts differently depending on where they are:

- **Scripts in `Assets/`** are compiled automatically into the default assembly, `Assembly-CSharp`, even if no assembly definition covers them. That's why the original project worked without one.
- **Scripts in a package** (under `Packages/`, or installed from Git) are compiled **only if an assembly definition (`.asmdef`) covers them.** Scripts with no `.asmdef` are silently skipped.

After the library and wrapper moved into the package, nothing compiled them. Importing the sample then failed with:

```
error CS0246: The type or namespace name 'M2MqttUnityClient' could not be found
error CS0246: The type or namespace name 'uPLibrary' could not be found
```

The sample itself compiled, because it's imported into `Assets/Samples/`, but the code it uses didn't exist.

### What each part does

| Field | Effect |
|---|---|
| The file itself | Compiles everything under `Runtime/` (the M2Mqtt library and the M2MqttUnity wrapper) into one assembly, `M2MqttUnity.dll`. |
| `"name": "M2MqttUnity"` | The assembly's name. Other `.asmdef` files use this name to reference it. |
| `"autoReferenced": true` | `Assembly-CSharp` references this assembly automatically, so any project's ordinary scripts can use the package without setup. That includes the imported sample and the robot simulator's own scripts. |
| `"versionDefines"` | Defines the `SSL` symbol. See section 2. |

There are some other benefits too:

- **Faster compiles.** The package builds as its own assembly, so editing a script in the consuming project doesn't recompile the MQTT library.
- **Clear ownership.** The library's namespaces (`uPLibrary.Networking.M2Mqtt`, `M2MqttUnity`) belong to one named assembly.

### Why the sample has no asmdef

Once imported, the sample lives in `Assets/Samples/...` and compiles into `Assembly-CSharp`. That assembly already references `M2MqttUnity` (because `autoReferenced` is true) and uGUI, so the sample needs no assembly definition of its own.

## 2. Why `SSL` is always defined

### What SSL is

SSL (Secure Sockets Layer) is the encryption protocol for network connections. Its modern replacement is **TLS** (Transport Layer Security), but "SSL" is still often used for both. It's the same technology that secures `https://`.

For MQTT:

- **Without TLS**, client and broker communicate in plain text, usually on port **1883**. Anyone on the network can read the messages, including the username and password.
- **With TLS**, the connection is encrypted, usually on port **8883**, and the client can check the broker's certificate.

### `SSL` in this code is a compile-time switch

In this codebase, `SSL` is also the name of a **compile-time symbol**. The M2Mqtt library wraps its encryption code in `#if SSL ... #endif`:

- **If `SSL` is defined**, the encryption code is compiled in, and encrypted connections are possible.
- **If `SSL` isn't defined**, that code is removed during compilation, and the client can only make plain connections.

The library was written this way because some very old .NET platforms it once targeted had no SSL support. Every platform Unity 6 supports does, so there's no reason to turn it off.

Defining `SSL` **does not turn encryption on.** It only makes it available. Whether a connection is encrypted is still chosen at runtime: set `isEncrypted` on `M2MqttUnityClient`, and use the broker's TLS port, usually 8883.

### Why the asmdef defines it, not Player Settings

The original project defined `SSL` in **Player Settings → Scripting Define Symbols**. Player Settings belong to the project, and a package can't ship them. Without a change, every project using the package would have to add `SSL` itself, and a project that forgot would silently lose encryption support.

Defining it in the package's own `.asmdef` makes it part of the package: it's always set for the package's code, in every project, with no setup.

### Why `versionDefines` with `"Unity"` and `"6000.0"`

An `.asmdef` file has no field that simply says "always define this symbol". The only way for it to define a symbol is `versionDefines`, which is conditional:

```json
{ "name": "Unity", "expression": "6000.0", "define": "SSL" }
```

- `"name": "Unity"` means the condition checks the Unity Editor version. This field can also be a package name, such as `com.unity.ugui`.
- `"expression": "6000.0"`: a single version with no brackets means "this version **or newer**".
- `"define": "SSL"`: when the condition is true, `SSL` is defined, for this assembly only.

The package's `package.json` requires Unity `6000.0` or newer, so this condition is true in every Editor that can use the package. In effect, `SSL` is always defined. `6000.0` was chosen to match that minimum version, so the condition reads as "every version this package supports".

## Possible issue CLAUDE pointed out: SSLv3

With `isEncrypted` on, `M2MqttUnityClient` requests `MqttSslProtocols.SSLv3`. SSLv3 is the original, long-insecure version of the protocol, and modern brokers reject it. So even with `SSL` defined, an encrypted connection will probably fail until the wrapper is changed to use TLS 1.2. That fix is not part of the UPM conversion.
