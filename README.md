# ClientSpoofer

A client-side **Minecraft 1.8.9** mod (Ornithe + Fabric Loader + Mixin) that lets you
control the **client brand** (`MC|Brand`) your game sends to servers, from an in-game
**OneConfig** panel or from launcher-supplied JVM flags.

It is built for people making **new clients and launchers**: you can change the brand
string at runtime, try alternatives quickly, and ship a sane default to your users.

---

## 1. How `MC|Brand` works in 1.8.9

When you join a multiplayer server, the client sends a *plugin message* (custom payload)
on the channel `MC|Brand`. The payload is one string: the client's "brand".

```
Client                                         Server
  |--- Handshake / Login ----------------------->|
  |<-- S01PacketJoinGame ------------------------|
  |--- C17PacketCustomPayload                    |
  |      channel: "MC|Brand"                     |
  |      data:    ClientBrandRetriever           |
  |               .getClientModName()  ---------->|  (read by server software / plugins / proxies)
```

- The string comes from `net.minecraft.client.ClientBrandRetriever.getClientModName()`.
  Vanilla returns `vanilla`. Fabric Loader normally patches this so servers see `fabric`.
  Forge reports `fml,forge`. Launchers and clients (Lunar, Badlion, ...) report their own.
- It is sent **once per connection**, right after joining. Changing the brand while
  connected has no effect until you **reconnect**.
- A vanilla 1.8.9 server ignores it. Bukkit-family servers, proxies and plugins
  (analytics, anti-cheat, compatibility layers) can read, log or filter on it.
- The same method also feeds the "Is Modded" line in crash reports, so spoofing is
  visible there too.

## 2. Why this matters for client and launcher developers

- **Servers that restrict unknown brands.** Some servers allow-list or block brands. A
  brand you have never tested might get you kicked or flagged. ClientSpoofer lets you
  find out in seconds, without rebuilding your client.
- **Compatibility testing.** Switch between `vanilla`, `fabric`, `fml,forge` and custom
  strings and check how a server or plugin reacts.
- **Shipping a default.** Pick a brand for your launcher's users and expose a switcher
  in the GUI. Users who hit a rejection can try another preset.
- **Launcher integration.** Your launcher can set the brand through a JVM argument, so
  no GUI interaction is needed (section 5).
- **Telemetry hygiene.** Choose what your client reports about itself.

## 3. Features

- Hooks `ClientBrandRetriever.getClientModName()` with a Mixin (`@Inject` at `HEAD`,
  `cancellable = true`).
- **Enable Brand Spoofer** switch. When off, the mixin does not touch the return value
  at all, so vanilla/Fabric behaviour is preserved exactly.
- **Brand Preset** dropdown: `Custom`, `Vanilla`, `Lunar Client`, `Badlion Client`,
  `Forge`, `Fabric`.
- **Custom Brand Name** text field (visible when `Custom` is selected).
- **Sanitising.** Control characters are stripped, the value is trimmed and capped at
  255 chars, and an empty value falls back to `vanilla`.
- **Log Brand** debug switch that writes the brand to the game log whenever it is queried.
- **Reset to defaults** button.
- **Launcher overrides** via system properties or environment variables.
- **Fail-safe.** If anything throws inside the resolver, the original brand is used.

## 4. Using it in-game

1. Launch 1.8.9 with Ornithe, ClientSpoofer, OneConfig and their dependencies.
2. Press **Right Shift** to open OneConfig and select **ClientSpoofer**.
3. Turn on **Enable Brand Spoofer**.
4. Choose a **Brand Preset**:

| Preset | Brand string sent |
|---|---|
| Custom | whatever you type in *Custom Brand Name* |
| Vanilla | `vanilla` |
| Lunar Client | `lunarclient:v2.15.1-2416` |
| Badlion Client | `badlion` |
| Forge | `fml,forge` |
| Fabric | `fabric` |

5. If a server rejects one brand, pick another preset, or choose **Custom** and enter
   any string, e.g. `OneLauncher` or `vanilla`.
6. **Reconnect to the server.** The brand is sent only when joining.

The default configuration is "enabled, preset Vanilla", so out of the box the server
sees `vanilla`.

## 5. Launcher integration (no GUI)

Overrides are read before the OneConfig settings and win over them:

| JVM property | Environment variable | Effect |
|---|---|---|
| `-Dclientspoofer.brand=OneLauncher` | `CLIENTSPOOFER_BRAND` | Forces this brand |
| `-Dclientspoofer.enabled=false` | `CLIENTSPOOFER_ENABLED=false` | Hard-disables spoofing |

Example launcher JVM args: `-Dclientspoofer.brand=MyLauncher`. The JVM property takes
priority over the environment variable.

## 6. Requirements

Runtime (put these in `.minecraft/mods`, or let your launcher install them):

- Minecraft Java Edition **1.8.9**
- **Ornithe** with Fabric Loader (use the Ornithe installer or a launcher that supports it)
- **Ornithe Standard Libraries (OSL)**
- **OneConfig** for 1.8.9 / Ornithe
- OneConfig's own runtime dependencies: **Fabric Language Kotlin** and
  **Compose Multiplatform / PolyCompose** (check the OneConfig Modrinth page for the
  exact current list)
- **ClientSpoofer** jar

Build:

- **JDK 21** (JDK 17 minimum; Loom needs a modern JDK). The mod compiles to Java 8
  bytecode via `--release 8`. Run the game itself on Java 8.
- Internet access to `maven.fabricmc.net`, `maven.ornithemc.net` and
  `repo.polyfrost.org`.

## 7. Building the jar

This repo does not ship the Gradle wrapper binary. Get it once, either way:

- Copy `gradlew`, `gradlew.bat` and the `gradle/wrapper/` folder from the
  [Ornithe template mod](https://github.com/OrnitheMC/ornithe-template-mod), **or**
- With Gradle installed, run `gradle wrapper` in the project root, using the Gradle
  version your Loom release requires.

Then:

```bash
# Linux / macOS
./gradlew build

# Windows
gradlew.bat build
```

The finished mod is `build/libs/clientspoofer-1.0.0.jar`. Do not use the `-sources`
jar. Copy it into `.minecraft/mods` next to the dependencies from section 6.

Run in a dev environment: `./gradlew runClient`. In dev you may need to drop the
OneConfig runtime dependencies into `run/mods`.

Dependency versions live in `gradle.properties`. Check
[ornithemc.net/develop](https://ornithemc.net/develop) for the loader, OSL and Feather
versions, and the OneConfig Modrinth/Maven pages for the OneConfig version.

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| Server still sees the old brand | You did not reconnect. Rejoin. |
| No ClientSpoofer entry in OneConfig | Check the log for missing dependencies (OneConfig, OSL, Kotlin, Compose). |
| Server kicks you with one brand | Try another preset or a custom string. |
| Brand does not change at all | Check `-Dclientspoofer.*` flags and env vars, which override the GUI. |
| Gradle fails to resolve OneConfig | Fix `oneconfig_version` and make sure both Polyfrost repos are reachable. |

Turn on **Log Brand** and look for `MC|Brand will be sent as '...'` in `latest.log`.

## 9. Limits and responsible use

- The brand is only a *string*. Sending `fml,forge` does not complete a Forge mod
  handshake, and sending a Lunar brand does not make you Lunar.
- Servers can use other signals (extra channels, behaviour, handshake data).
- Use this to test compatibility and to pick an honest default for your own client.
  Do not use it to bypass bans or violate a server's rules or another client's terms.

## 10. Project layout

```
src/main/java/dev/clientspoofer/
  ClientSpooferMod.java            entrypoint + brand resolution (overrides, config, fallback)
  config/SpooferConfig.java        OneConfig panel and presets
  mixin/MixinClientBrandRetriever  the @Inject at HEAD of getClientModName()
  util/BrandSanitizer.java         input cleaning
src/main/resources/
  fabric.mod.json
  clientspoofer.mixins.json
  assets/clientspoofer/icon.svg
.github/workflows/build.yml        CI build + tag release
```

## 11. Continuous integration (GitHub Actions)

`.github/workflows/build.yml` builds the mod on every push, pull request and manual run
(`Actions` tab, `Run workflow`), using JDK 21.

- The built jar is uploaded as a workflow artifact named `ClientSpoofer-<commit sha>`.
  The `-sources` jar is excluded.
- If the repo contains the Gradle wrapper, the workflow validates and uses it. If not, it
  falls back to the latest Gradle and prints a warning. Commit the wrapper
  (`gradlew`, `gradlew.bat`, `gradle/wrapper/`) for reproducible builds.
- **Releases:** push a tag starting with `v` and the workflow attaches the jar to a
  GitHub release with generated notes:

```bash
git tag v1.0.0
git push origin v1.0.0
```

Keep `mod_version` in `gradle.properties` in step with the tag, because the jar name
comes from it.

## 12. License

MIT (declared in `fabric.mod.json`; add a `LICENSE` file before publishing).
OneConfig has its own license terms. Follow them if you redistribute it.
