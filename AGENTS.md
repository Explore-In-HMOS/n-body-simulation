# N Body Simulation

HarmonyOS smart watch app that simulates gravity between five textured bodies (sun, earth, moon, mercury, venus) and renders them with ArkGraphics 3D in a `Component3D` over a Milky Way background. Drag orbits the camera, pinch zooms, the arrows change the focused body and the middle button cycles the speed (x0.25 to x4). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a router map |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`); model version 6.1.1 |
| Kits | ArkGraphics 3D (`Scene`, `SceneResourceFactory`, `Camera`, `Environment`, `ShaderMaterial`, `SphereGeometry`) |
| Permissions | None |
| Tested on | Huawei Watch 5 (README) |
| Bundle name | `com.hmosdemos.wearable.n_body_simulation` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Loading screen; pushes `SimulationPage` at once |
| `entry/src/main/ets/pages/SimulationPage.ets` | `bodyParams`, scene, material, environment and camera setup, update timer, touch and button controls |
| `entry/src/main/ets/common/Body.ets` | Physics state of one body and the static `Body.bodies` list |
| `entry/src/main/ets/common/OrbitCameraHelper.ets` | Orbit and pinch zoom camera math |
| `entry/src/main/ets/common/VectorMath.ets` | Vector and quaternion functions, `lookAt` |
| `entry/src/main/resources/rawfile/Planets/`, `Environment/` | Body textures and the equirectangular background |
| `entry/src/main/resources/rawfile/shaders/custom_shader/` | Sample shader files; no code loads them |
| `entry/src/main/resources/base/profile/router_map.json` | Route `SimulationPage` |

## How the simulation works

- Velocity Verlet, in this order for all bodies: `updatePositions` and `updateRotation`, then `calculateTotalAccelerationApplyingToObject`, then `updateVelocities`. Keep the three passes separate.
- `G` is 1 and masses, distances and velocities in `bodyParams` are tuned to it; they are not real units.
- Bodies below `massThreshold` (0.02) feel gravity but exert none. The mercury body (mass 0.01) is one.
- Positions are drawn relative to `Body.focusedObject`, so the focused body stays at the scene origin. Bodies with `focusable: false` (moon) are skipped by the arrows.
- To add a body, add an entry to `bodyParams` and its texture to `materialPaths`; `imageReference` is the map key.
- The time step is fixed (1/30 s times the speed factors) and does not use elapsed time. `setInterval` gets `oneOverFPS` (1/30) as its delay, which is in milliseconds, so the real rate depends on the device; changing the delay changes the visible speed.
- The timer is never cleared and `Body.bodies` is static; clear both if the page can be reopened.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch; the README says the simulator is not supported. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`. `OrbitCameraHelper.ets`, `VectorMath.ets` and `custom_material_sample.frag` carry Huawei Apache-2.0 headers; keep them.
