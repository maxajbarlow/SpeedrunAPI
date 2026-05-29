# SpeedrunAPI — Minecraft 26.1.2 port

First link of the MCSR dependency stack (needed by StandardSettings, SeedQueue, etc.).

## How

Upstream already had a `26.1` branch (loom 1.16-SNAPSHOT, Java 25, Mojang mappings,
`target_version=26.1-26.1.2`). This branch is based on it with:

- `minecraft_version` 26.1 → **26.1.2**
- `fabric_api` → `0.149.1+26.1.2`
- added the foojay JDK 25 toolchain (auto-provision) to `settings.gradle` + `build.gradle`

No source changes were required — the 26.1 API surface already matches 26.1.2.

## Build + verification

```
./gradlew build    # -> build/libs/speedrunapi-2.1+26.1.2.jar (config API + 5 mixins, 85 classes)
```

**Runtime-verified** via Loom `runClient` (offline dev auth) on a live 26.1.2 client:

```
Loading ... mods: ... speedrunapi 2.1+26.1.2
(FabricLoader/Mixin) Compatibility level set to JAVA_25
(Minecraft) Backend library: LWJGL version 3.4.1-snapshot
```

The client launched with a real OpenGL context, SpeedrunAPI loaded, **its 5 mixins applied
with no failures**, and the client reached the title screen + resource reload cleanly.
(The config-screen UI still benefits from a manual click-through, but library load + mixin
application — the things that crash on a bad port — are confirmed.)
