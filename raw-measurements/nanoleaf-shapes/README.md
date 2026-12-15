# Nanoleaf Shapes (NL42) – raw measurements for PR #5220

Same controller (firmware 12.4.x), power supply and plug (IKEA INSPELNING, Zigbee, 0.1 W resolution, read every 2 s) in all runs.

| Folder | Layout | Date | Lights-off standby |
|---|---|---|---|
| `full_19L_20S` | 19 large + 20 small panels + controller | 2026-11-14/15 | 1.7 W |
| `subset_8L_14S` | 8 large + 14 small panels + controller (others physically disconnected); same files as in PR #5220 | 2026-11-22 | 1.4 W |
| `scenes_2026-12-15` | full layout, static scenes | 2026-12-15 | 1.5 W |

Powercalc Measure grids (10/10 steps, 4 s settle, one sample per point). At bri 1 the controller sometimes drops to a low-power state, so that row alternates between two levels.

Scenes: "large only" and "small only" are static scenes made in the Nanoleaf app (white 4000 K, the other panel type black). "All" is `light.turn_on` with `color_temp_kelvin: 4000`. Each point: 10 s settle, then five readings about 2 s apart. The 9.4 W reading in the "off" row is a single spike right after switching off.
