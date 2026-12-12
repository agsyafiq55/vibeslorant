# Sounds in Vibeslorant

All sound is embedded in `index.html` as MP3 data (`window.__BFSD`) and played with the Web Audio API.

## New sound pass (Dec 2026)

Every sound below was made for this game by mixing and processing public-domain (CC0) recordings with synthesized layers. No attribution is legally required for CC0, but the sources are listed here.

| In game | Sound | Made from |
|---|---|---|
| Revolver | `g_revolver` | Synthesized crack, blast and low thump; CC0 snare `sn_dolf`, impact `perc_impact1`, kick `drum_heavy_kick`, click `perc_snap2`; synthetic street echoes |
| Shotgun (with pump) | `g_shotgun` | Synthesized layers; CC0 `sn_generic`, `perc_impact2`, `drum_heavy_kick`; synthesized pump clacks |
| SMG (3 variations) | `g_smg0-2` | Synthesized layers; CC0 `sn_dolf`, `perc_impact1`, `drum_heavy_kick` |
| LMG (3 variations) | `g_lmg0-2` | Synthesized layers; CC0 `sn_dolf`, `perc_impact1`, `drum_heavy_kick` |
| Jump / landing | `m_jump`, `m_land` | CC0 `perc_swoosh`, `drum_heavy_kick`, `perc_impact2`; synthesized gravel and breath |
| Background music loop | `mus_bed` | Synthesized low drone and dissonant strings; CC0 `ambi_drone`, `ambi_haunted_hum`, `ambi_glass_hum`, `ambi_choir`, `ambi_dark_woosh` |
| Tension layer (zombies close) | `mus_tension` | Synthesized tremolo strings and low pulse; CC0 `ambi_glass_rub` |
| Distant ambience | `st_*` | CC0 `misc_crow`, `misc_cineboom`, `ambi_glass_rub`, `ambi_choir`, `perc_door`, `perc_impact1`; synthesized wails and debris |
| Weapon pickup / switch / empty click | `ui_rack`, `ui_switch`, `ui_dry` | CC0 `perc_snap`, `perc_swoosh`; synthesized metal clicks |
| Death | `ui_death` | CC0 `misc_cineboom`, `ambi_choir` |

### Where the CC0 recordings come from

The named recordings are the built-in samples of [Sonic Pi](https://github.com/sonic-pi-net/sonic-pi/tree/main/etc/samples), which come from freesound.org and are released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) (see that folder's README). Original freesound pages:

- `sn_dolf`: freesound.org/people/Dolfeus/sounds/57534
- `sn_generic`: freesound.org/people/hullum/sounds/415582
- `perc_impact1`: freesound.org/people/hullum/sounds/415578
- `perc_impact2`: freesound.org/people/hullum/sounds/415581
- `perc_snap`: freesound.org/people/SoundCollectah/sounds/109400
- `perc_snap2`: freesound.org/people/Peram/sounds/158615
- `perc_swoosh`: freesound.org/people/hullum/sounds/415580
- `perc_door`: freesound.org/people/hullum/sounds/415579
- `drum_heavy_kick`: freesound.org/people/Zajo/sounds/4832
- `misc_crow`: freesound.org/people/davidworksonline/sounds/54973
- `misc_cineboom`: freesound.org/people/Northern_Monkey/sounds/177242
- `ambi_drone`: freesound.org/people/Autistic%20Lucario/sounds/195341
- `ambi_haunted_hum`: freesound.org/people/kaligari/sounds/35392
- `ambi_glass_hum`: freesound.org/people/kaligari/sounds/35391
- `ambi_glass_rub`: freesound.org/people/ani_music/sounds/198403
- `ambi_choir`: freesound.org/people/Exsomniel/sounds/207809
- `ambi_dark_woosh`: freesound.org/people/EcoDTR/sounds/27281

## Older sounds still in the build

The player hurt sounds and the zombie growl/death sounds were added by an earlier build and are unchanged; their source is not recorded. The old gun recordings were removed in this pass.
