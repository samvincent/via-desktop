# Notes: Cipulot EC keyboards with via-desktop

Context for our setup (EC Pro X, EC60X, EC980C - all Cipulot EC boards running
custom QMK builds from the `cipulot-ec-sam-via` branch of
`samvincent/qmk_firmware`).

## Symptom

VIA connects to the board, but:

```
Loading lighting/menu data failed
Device: EC 980C
Vid: 0x6369
Pid: 0x6BBE
```

and the EC calibration / lighting menus never appear (a freshly built,
uncalibrated board also shows no keys in the key tester until calibrated).

## Causes, in the order we hit them

1. **Firmware missing the VIA panel implementation.** The EC980C in QMK
   upstream has no `post_rules.mk`, so a VIA-enabled build compiles without
   `via_ec.c`-style code. Every custom menu query then returns
   `id_unhandled`, and VIA aborts the whole menu load on the first one.
   Fix: vendor `via_ec_indicators.c` from `cipulot/qmk_userspace_via` into
   the keymap (see the `sam_via` keymap on the `cipulot-ec-sam-via` branch).
   Its menu value IDs match the public `legacy_ec_980c` definition exactly
   (indicators 1-9, actuation 10-16, calibration 17-20).

2. **Stale via-desktop build.** The bundled VIA app code must be new enough
   to parse the definition's menu features (constraints, button actions).
   An old build throws while loading the menus even when the firmware is
   correct. Fix: rebuild from latest `the-via/app`:

   ```sh
   ./build-via.sh      # clones the-via/app, refreshes keyboard definitions, builds the SPA
   npm install
   npm run make        # -> out/via-desktop-darwin-arm64/via-desktop.app
   ```

   then replace `/Applications/via-desktop.app` and clear quarantine:
   `xattr -dr com.apple.quarantine /Applications/via-desktop.app`.

## How the pieces fit

- Definition lookup: vpid `(VID << 16) | PID` - the EC980C (0x6369:0x6BBE)
  is vpid `1667853246`, served by usevia.app as
  `definitions/v3/1667853246.json` ("EC 980C", legacy rev).
- VIA requires the firmware to echo every custom menu query; one
  `id_unhandled` response fails the entire menu load.
- No definition overrides were needed: the public definition matches the
  vendored panel once the firmware implements it.
