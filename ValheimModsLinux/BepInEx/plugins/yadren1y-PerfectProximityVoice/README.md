# Perfect Proximity Voice 0.5.8

Proximity voice chat for Valheim. The server forwards mono Opus audio at 20 kbit/s to players within its configured range. Install the mod on the host or dedicated server and on every participating client.

## Настройки

Конфиг создаётся при запуске в `BepInEx/config/perfect.proximity.voice.cfg`.

- `[Voice] PushToTalk` задаёт клавишу передачи. По умолчанию V.
- `[Voice] ActivationMode` переключает режим между удержанием (`Hold`) и включением по нажатию (`Toggle`).
- `[Voice] RangeMeters` на сервере задаёт радиус пересылки. По умолчанию 25 м.
- Громкость отдельных игроков настраивается через **Esc → Список игроков**. Значения выше 100% усиливают входящий голос.
- `[Diagnostics] VoiceTestLogging = false` отключает периодические записи статистики.

Индикатор микрофона привязан к иконке силы и масштабируется вместе с HUD. В секции `[HUD]` доступны два отступа.

```ini
[HUD]
MicIconOffsetX = 94
MicIconOffsetY = 8
```

Положительный X сдвигает индикатор вправо, положительный Y — вниз.

## Installation

Install through a Thunderstore-compatible manager. For a manual upgrade, replace the files in your existing mod folder inside `BepInEx/plugins` with both DLLs from the ZIP's `plugins` directory. Remove the obsolete `Concentus.dll` and any `System.*.dll` files shipped inside this mod's folder by older builds.

The microphone indicator follows the Forsaken power icon. Set `MicIconOffsetX` and `MicIconOffsetY` in `[HUD]` to adjust its position. Their defaults are 94 and 8. Positive values move it right and down respectively.

## Build from source

Run `BUILD_MOD.bat`. If automatic detection fails, set `VALHEIM_MANAGED` to Valheim's `valheim_Data/Managed` directory and `BEPINEX_CORE` to the folder containing `BepInEx.dll`. The adapted Concentus codec and its license are included in `Codec`.
