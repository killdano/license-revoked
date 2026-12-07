# Handoff: License Revoked

A GTA 1-style open-world game for the Pebble Time 2 (emery), written in C
against the Pebble SDK. ~8,300 lines across `src/c/`. It runs, it is fun,
and as of September 2026 it has an economy: money off bodies, a strip club,
a gun store that sells and calls the police, and taxi fares.

Read the **September 2026** chapter at the top of `README.md` first. It
describes the game as it is; the rest of the README is the original
engineering log and still worth reading for the bugs it records.

---

## December 2026 — Time 2 memory check for the in-game cards

The current game has 209,320 bytes free for additional resources. How much RAM it can
spare during play is still unknown. The cards need a linked size and a peak heap
measurement on a Time 2 with every game feature enabled. [Issue
#6](https://github.com/killdano/license-revoked/issues/6)

| Time 2 measurement | Bytes | How to interpret it |
| --- | ---: | --- |
| Resource pack | 52,824 of 262,144 | 209,320 bytes available for resources, including any card code stored there. |
| SDK image footprint | 65,575 of 131,072 | The build estimates 65,497 bytes available before runtime allocations. |
| Packaged virtual image | 65,582 | Decoded from the Time 2 binary. The SDK 4.44 build uses header version 0x10.01, whose size fields extend past 65,535. |
| Current AppMessage buffers | 0 requested | The app opens no inbox or outbox. Its packaged message-key dictionary is empty. |

The baseline is `main` at `17ec156`, version 0.6.0. To repeat the check, open the
Build job’s **EMERY APP MEMORY USAGE** report. Its **pbw** artifact includes the
commit in `build-info.json`. Inside the PBW, compare `emery/manifest.json` with the
length of `emery/app_resources.pbpack` and read `virtual_size_total` from
`emery/pebble-app.bin` with the PebbleOS header reader. The SDK's ELF section sum and
the packaged field above measure different things. [Build and
artifact](https://github.com/killdano/license-revoked/actions/runs/47303963565) ·
[PebbleOS header
reader](https://github.com/coredevices/PebbleOS/blob/7416f78a1dc6d00d91f42a28c68918ae92bcfbbc/tools/app_header.py)

### Measuring the remaining RAM

Record the firmware version and minimum free heap on a Time 2 with sound playing.
Sample the street, an interior and the pause menu. The game allocates its window,
layer and timer at runtime. The SDK estimate above precedes those allocations.

There was no buildable shared-card revision to size on December 7. When one is
available, measure the linked code, card state, largest decoded image and buffers that
coexist during receipt and drawing. For scale, a 41 × 41 image at one byte per pixel
takes 1,681 bytes before row padding and metadata. A trial with a 3,072-byte inbox and
a 96-byte outbox would request another 3,168 bytes before SDK overhead.

Size each direction from its largest encoded dictionary. Check the corresponding
`app_message_inbox_size_maximum()` or `app_message_outbox_size_maximum()`, then verify
the buffers open successfully. On the watch, measure the peak while a message arrives
over a music card, the heap recovered on dismissal, and the minimum over repeated
opens. If the cards cannot fit with every game feature present, Dan asked to close #6
as not planned.

### Routing and controls to try if the memory check passes

The Android port runs the game locally. It provides no card feed to the watch. The
watch game has its own UUID. Verify the phone bridge can target that UUID while the
game is in front, deliver a message once, and receive acknowledgements. Check music
metadata and controls through the Pebble phone app's music source. This would involve
License Revoked, the shared cards library and whichever MirrorMsg/Dash companion owns
the sender if routing needs a change.

For an input trial, start the music swipe at bottom centre, clear of the zoom edge on
either mirror setting. The floating stick already accepts a touch there. A short or
sideways drag should still move the player. Verify that a recognised upward swipe
releases the stick, that card gestures stay within the overlay, and that dismissing it
restores both touch and button controls. Bluetooth delivery, peak heap, and the feel
of this gesture require a watch and phone.

## September 2026 — historical size measurements

The toolchain at the time stored the virtual image size in 16 bits. Its 65,535-byte
ceiling drove the options below. SDK 4.44 packages a wider field, as measured above.
Keep every current game feature when investigating #6.

To inspect the ELF locally, use the SDK's copy of `arm-none-eabi-size`.

```sh
find ~/.local/share/pebble-sdk -name arm-none-eabi-size    # not on PATH
<that> build/emery/pebble-app.elf
```

`update.sh` also prints the ELF size. At the time, a modern GCC measured 60,090 bytes,
compared with 59,629 for the as-received build. The older SDK compiler produced
roughly 9% more code, and the owner reported 600–800 bytes of margin on the
as-received build. Earlier size experiments included the following.

1. `-DWR_TAXI=0` in `wscript` — about 700 bytes.
2. `-flto` — saved 750 on a host link; untested against the SDK's linker.
3. Player knockdown (`knockdown_check()` and the arc in `game_step()`),
   about 500; grenades (`B_GRENADE`), about 300.

`-DWR_BOATS=1` brings the boats back for about 2.4 KB. It will not fit with
everything else; the owner chose the club, the store and the taxi over them.

### Where the bytes are

```
wr_render.o  ~14.2 KB   projection, rasteriser, roads, lots, HUD
wr_ent.o     ~11.3 KB   driver, police, helicopter, physics, particles
wr_game.o     ~7.9 KB   player, weapons, wanted level, bullets
wr_city.o     ~7.5 KB   roads, lots, props
wr_model.o    ~5.9 KB   part tables and the ped/car rigs
wr_inside.o   ~4.3 KB   money, club, store, taxi
wr_audio.o    ~2.3 KB   synth
```

bss is 7,124: `g_ent` (44×36), `g_prop`, `s_item`, `g_gib`, `g_lot`. All
pools are at their measured peaks. Police may evict a distant civilian or
corpse when the table is full (`free_slot_evict()`), so `MAX_ENT` is safe
at 44; the helicopter always gets the last slot.

### How to find more

Every `gfx_part()`/`gfx_taper()` call site costs 40–60 bytes of argument
setup. Anything static belongs in a `PartRec` table (`wr_gfx.h`) — that is
where the last 3 KB came from. The remaining hand-written calls are the
animated ones (limbs, doors, rotors) and the car body/cabin, which take
palette colours. Duplicated blocks are the other place: the crash physics
was two mirrored copies, the boat drivers were two functions, police
bullets were spawned in three places.

---

## Build and test

```sh
cd /mnt/c/dev/license-revoked && pebble build      # WSL2 Ubuntu
bash update.sh                                     # unzip+build+open folder
```

`pebble-tool` from PyPI via `uv`, pinned to Python 3.13.

**The host harness is the development loop.** `tools/hostcheck/` builds
the game against a stub `pebble.h` with host gcc.

```sh
cd tools/hostcheck
make check          # the gating suite (now includes air, garage, inside, taxi)
make <target>       # one harness
make bench          # render cost per frame (0.11 ms on a host)
make fuzz           # 150k frames of random input under ASan/UBSan
```

New tools, all in `tools/hostcheck/` and built by hand
(`gcc -std=c11 -O2 -I. -I../../src/c $(ls ../../src/c/*.c | grep -v main.c) stubs.c <tool>.c`):

- `snap.c` — real frames to PPM. You can *see* the game. Use it before
  touching anything visual.
- `worldmap.c` — the classifier top-down, junctions marked.
- `traffic_trace.c` — every vehicle's path for a minute. Spirals, beach
  excursions and lane errors are obvious in it.
- `sounddump.c` — every effect and generator to WAV.
- `-DWR_TRACE` with `wr_trace_ent = <index>` prints the driver's state per
  frame, including what capped its speed.

### The trap, still

**A change that produces byte-identical output is evidence about your
instrument, not your code.** This project's history is full of it, and
this round found three more: the `systems` traffic assertion counted parked
cars as stalled traffic; the `features` ambulance assertion checked for an
empty slot that a spawn refilled in the same step; and the SWAT failure
turned out to be the entity table being full of corpses. In every case the
game code was fine and hours could have gone into "fixing" it. Assert
properties, and when a number will not move, look at the test.

---

## Architecture

### Nothing about the world is stored

`cell_at_point()` is a pure function of position. Roads are described once
by `road_here()`; everything reads roads through it. Do not introduce a
second road test anywhere — that is exactly what produced kerbs across
carriageways and crosswalks on straight roads.

`road_point()` steps along a road, following the ring's wobbled arc.
Use it for any probe ahead of a vehicle; a straight probe leaves the ring
on a bend.

### The driver

`drive_along()` in `wr_ent.c` — pure pursuit with a lane offset and a
one-shot junction decision kept in `Ent.wep`/`vx`/`vy`/`vz` while it
executes. `Ent.spin` is the stall clock on a live vehicle (only a wreck
tumbles); `Ent.aux` is per-type scratch (fare flag, indoor role). Do not
use `anim` or `door` for anything: `ent_update()` counts them down every
frame — that is the bug that broke the old stall recovery and, briefly, the
ambulance.

### Interiors

`wr_inside.c`. One room builder from a `Fit` table per venue, a door prop
in the front wall, the outside world reset on the way in and out, and
per-frame house rules. `Inside g_in` holds everything: the meter, the
level, who is walking you out, the alarm, per-venue bans and stolen stock
(eight venues, hashed from the door position). Indoor people carry a role
in the low byte of `Ent.aux`; a dancer's clothing level is bits 8–9 and a
patron she is busy with is in bits 10–15. Money gibs carry `GIB_CASH`
(become pickups) or `GIB_BILL` (pay when they land).

### Light

`gfx_shade(normal, bright, dark)` — one light riding the camera. Buildings
and every box use it. If something looks flat, it is not going through it.

---

## Traps that have already cost time

- **`>>` on negatives rounds toward negative infinity.** `fmul()` for
  movement; `* 4` not `<< 2` on anything that can be negative (UBSan).
- **`road_here()` returns up to four roads.** Arrays are `Road r[4]`.
- **`PROP_HP`, `PROPD`, `PROPC`, `DEBRIS`, `PROP_OFF` all index by prop kind.**
  Adding a prop means adding to all of them; `PROP_OFF` needs its
  cumulative count.
- **Adding a weapon** means `WEP_RANGE`, `WEP_DMG`, `WEP_COOLDOWN`,
  `WEPC`, `WNAME`, `WEPDIM`, `WEPBODY`, and `Player.inv[]` grows with it.
- **The map is identical on every seed.** `hash2()` has no seed. Thirty
  tests hardcode seed 6.
- **The room is at (240, 240) tiles.** Anything thrown out of it lands in a
  world with no ground; `game_step()` puts you back.

---

## Owner's working style

He plays the build and reports in batches, often with screenshots. He
wants direct, honest reporting, including when something did not work or a
test measured the wrong thing. Ship a full zip after each round
(`update.sh` applies it and builds), and tell him what is verified versus
what is inspected but unproven. Nobody here can hear the audio: `sounds/`
in the zip is for him to judge.
