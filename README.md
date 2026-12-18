# Metal Slug 2X

A patch for Metal Slug 2 (Neo Geo, 1998) that removes most of its slowdown and brings it to about the speed of Metal Slug X.

It is still Metal Slug 2: same stages, enemies, graphics, sound and rules. Only the first program ROM is changed (35,865 bytes of 1 MB).

Fully tested on MAME and MiSTer FPGA.

## How it differs from Metal Slug 2 Turbo

Metal Slug 2 Turbo, trap15's older hack (`mslug2t` in MAME), changes how the main loop waits for the screen. In the original, an update that finishes late still has to wait for the next refresh before the following one can start. Turbo skips that wait. It's a tiny change, 75 bytes including the "TURBO" text, and it makes the slowdown milder, but each update takes the CPU as long as before. It plays the same game as the original.

This patch does the opposite. The wait stays as it was (Metal Slug X has it too), and the heavy routines themselves are rewritten to run faster, so far fewer updates are late in the first place.

## Applying the patch

Use any IPS patcher, such as Floating IPS or Lunar IPS. No ROMs are included.

**MAME (`mslug2.zip`)**

1. Extract `241-p1.p1` from your `mslug2.zip`.
2. Apply `241-p1.p1.ips` to it.
3. Put it back in the zip under the same name.

MAME will complain about a wrong checksum for `241-p1.p1`. That is expected, and the game runs anyway. The patch is for the `mslug2` set, not `mslug2t`.

**`.neo`**

Apply `Metal Slug 2X (neo).ips` directly to your Metal Slug 2 `.neo` file. The patch leaves the header alone, so a different title or year in there doesn't matter.

| File | | CRC32 | SHA-1 |
|---|---|---|---|
| `241-p1.p1` | original | `2a53c5da` | `5a6aba482cac588a6c2c51179c95b487c6e11899` |
| | patched | `654a6ae3` | `2849f82d99b253af3fa21ef63d5924416bfe3f2c` |
| `.neo` | original | `ac0aa8ef` | `0b395461dcb24f0fdeba5491d4fe71bcf2640f4b` |
| | patched | `ee23b096` | `9275db68bb44ce4af6de0c98e923995a39c30878` |

The `.neo` checksums include the header, so yours may differ even if the ROM data is good.

## Results

Average screen refreshes per game update (2.00 is full speed, 30 fps):

| Scene | Original | Turbo | Patched | Metal Slug X |
|---|---|---|---|---|
| Mission 1, 2 players | 3.27 | 3.01 | 2.01 | 2.11 |
| Mission 2, 2 players | 2.18 | 2.08 | 2.02 | 2.03 |
| Mission 3, 2 players | 3.20 | 2.76 | 2.14 | 2.31 |
| Mission 3 train boss, 2 players | 3.18 | 2.77 | 2.26 | 2.15 |
| Mission 4, 2 players | 3.32 | 2.89 | 2.31 | 2.40 |
| Mission 5, 2 players | 3.40 | 2.85 | 2.37 | 2.41 |
| Mission 6 rope bridge, 2 players | 3.95 | 3.47 | 2.60 | 2.77 |

Metal Slug X has more and different enemies in the same stages, so that column is a reference, not an exact comparison.

In Mission 6, Turbo still takes 4 refreshes or more for 31-46% of its updates, against 1-9% for the patch and 10-21% for Metal Slug X.

Some slowdown remains. Across 88 test scenes, 15% of updates still miss full speed, down from 58%. The bridge in the final mission is one of the worst spots.

## What was changed

The starting point was a comparison of the two games' code. Some of X's optimizations give different results on Metal Slug 2's data: its hit detection, for example, can pick a different target when an attack hits several enemies. In those cases the original Metal Slug 2 routine was rewritten to do the same job in less time.

- **Terrain collision:** the biggest cost. Map lookups are written inline, and the hitboxes of moving platforms are kept instead of being recalculated for every check.
- **Sprites:** faster animation scripts, list building, sorting and upload. The original also keeps clearing sprite rows that are already empty; a small table now tracks those so they can be skipped.
- **Hit detection:** same hits in the same order, with less repeated work.
- **Palettes and backgrounds:** only uploaded when something has changed.
- **Mission 1 heat haze:** about 63% of its interrupts rewrote values that were already there. Those writes are now skipped, and the rest land on the same scanline and pixel as before.
- **Leftover interrupt:** the original leaves a timer interrupt running with nothing to do, thousands of times per second. It is now turned off.
- **Smaller things:** palette fades and HUD text.
- **Mission Complete tune:** the scene after a boss lasts a fixed number of updates, and the original's slowdown always gave the tune (7.1 s) time to finish. At the new speed the next screen started about half a second early and cut it off. Now, once the screen has faded to black, it waits until the tune is over. Nothing else in the game changes.

## Testing

The original and patched games were run in MAME from the same 88 savestates, covering all six missions, with identical inputs. Work RAM and video memory were compared after every update, for 300 updates per scene. Longer runs (3,000 updates in 19 scenes, 6,000 from power-on) were compared the same way. Everything matched, leaving out the few memory cells the new code uses for its own tables and work data.

The rewritten collision, hit detection, sprite and HUD routines were also run against the originals in a CPU emulator, using inputs captured from the game plus random ones.

The game has also been played from start to finish in MAME with one player, and on MiSTer FPGA with two. It hasn't been tried on an original AES or MVS yet, so reports are welcome.

Three things follow real time instead of game updates, so they can line up differently now that the game is faster: the music cue when a boss appears, an occasional skipped clear of a few sprite rows, and the new wait for the Mission Complete tune.

## Changes

- **2026-12-18:** the Mission Complete tune is no longer cut off. Re-apply the new patch to an unpatched ROM: an IPS patch doesn't stack on the old one.
- **2026-12-17:** first release.

Completely vibe coded.
