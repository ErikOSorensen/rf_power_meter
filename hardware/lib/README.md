# Project KiCad Library

Project-local symbols, footprints and 3D models that are not in the
standard KiCad libraries, or that we want pinned to a specific part.

| Path | Contents |
|------|----------|
| `rf_power_meter.kicad_sym` | Symbols, each with footprint, datasheet, manufacturer and MPN fields filled in. |
| `rf_power_meter.pretty/` | Footprints, copied from KiCad's libraries with the 3D model path made project-relative. |
| `3dmodels/` | STEP models referenced by the footprints. |

## Parts

| Symbol | Footprint | 3D model | Part |
|--------|-----------|----------|------|
| `SMA_132289` | `SMA_Amphenol_132289_EdgeMount` | `SMA_Amphenol_132289_EdgeMount.step` | Amphenol RF 132289, SMA jack, 50Ω, PCB edge mount. RF input on every head. |
| `RJ45_RJHSE-5380` | `RJ45_Amphenol_RJHSE5380` | `RJ45_Amphenol_RJHSE5380.step` | Amphenol RJHSE-5380, RJ45 8P8C jack, shielded, through hole, no magnetics, no LEDs. Main-unit ports. |
| `RJ45_WE-615108150221R` | `RJ45_Wuerth_615108150221R_MidMount` | `RJ45_Wuerth_615108150221R_MidMount.step` | Würth WR-MJ 615108150221R, RJ45 8P8C, mid-mount in a board-edge cutout, shielded, tab down, THR, no magnetics, no LEDs. Sensor heads. Footprint drawn from the datasheet (not vendor-supplied); verify against a sample before ordering boards. |
| (schematic uses `lb3th:W5500-EVB-PICO`) | `W5500-EVB-Pico_Socketed` | `W5500-EVB-Pico_Socketed.step` | WIZnet W5500-EVB-Pico on two 1x20 2.54 mm pin sockets. Main-unit controller. |
| (schematic uses `Connector:Conn_01x02_Pin`) | `JST_VH_B2P-VH_1x02_P3.96mm_Vertical` | `JST_VH_B2P-VH_1x02_P3.96mm_Vertical.step` | JST B2P-VH, 2-pin VH header, 3.96 mm pitch, vertical, through hole. Main-unit power input. |

**SMA footprint note:** the board edge belongs at x = +2.54 mm in the
footprint's frame (the F.Fab line where the slotted body ends and the
1.65 mm flange begins). The flange then sits outside the board, between
the edge and the enclosure end plate; see the enclosure section in
`../README.md`.

**RJ45 model note:** the STEP is Amphenol's own model for the LED-less
RJHSE-5380 (KiCad only ships the RJHSE-538X LED variants). Its origin is
the centre between the two mounting pegs with the body lying flat, so the
footprint places it with offset (3.56, 2.54, 0) mm and rotation
(-90, 0, 180) degrees to land on the pads, which have pin 1 at the origin.

**Würth RJ45 model note:** Würth's own STEP (2018). Its origin is between
the pin rows with the guide pegs at y = 7.22 and its z axis points into
the board, so the footprint places it with rotation (0, 180, 0) and offset
(0, -7.22, 2.25). Checked by rendering: all eight pins land in their pads,
the pegs in the guide holes and the shield pins in the SH pads. The model
shows the body 7.45 mm above the board top, 1.4 mm below the underside and
the front face 2.3 mm beyond the board edge, which differs from the 10.65 /
1.65 / 1.13 mm quoted in the enclosure section of `../README.md`; verify
against the datasheet drawing before relying on either.

**W5500-EVB-Pico note:** the footprint origin is pin 1 (GP0, USB end)
and the pads are the two 1x20 sockets, 17.78 mm apart. The STEP is
WIZnet's board model composed with KiCad's `PinHeader_1x20_P2.54mm_Vertical`
(soldered under the Pico) and `PinSocket_1x20_P2.54mm_Vertical` (on this
board), re-origined to pin 1 at the socket seating plane, so the footprint
places it with no offset or rotation. The Pico PCB outline (21 x 75 mm) is
on F.Fab and F.SilkS; the RJ45 jack projects 4.7 mm beyond the Pico PCB end
(Dwgs.User) and is meant to pass the main board edge and the enclosure
wall. The courtyard covers the sockets only: the Pico's underside is
11.0 mm above the board and the jack's lowest point 8.0 mm, so parts may
sit underneath. The SWD pins (41-43 in the symbol) are a header on top of
the module and have no pads. WIZnet's model has a 0.41 mm thick PCB, so
real heights above the board may differ by about a millimetre.

**JST VH model note:** KiCad ships the `Connector_JST` footprint for the
B2P-VH but no 3D model for it, so the footprint is copied here unchanged
apart from the model. The STEP (SolidWorks export, 2023) has its origin
midway between the two pins at the seating plane with its y axis pointing
up from the board, so the footprint places it with rotation (-90, 0, 0)
and offset (1.98, 0, 0). Checked with `kicad-cli pcb export step`: both
pins land on the pad centres and the body matches the F.Fab outline, with
the locking wall on the side away from the footprint's +y edge.

**Mid-mount RJ45 note:** the shield pads sit flush against the board
cutout, exactly as the Würth drawing specifies, so KiCad's default
0.5 mm copper-to-edge DRC rule flags two violations on them. Add a DRC
exclusion for those two pads (or relax the rule for that footprint)
rather than shrinking the pads.

## How it is wired in

Each KiCad project directory (`main_board/`, `sensor_heads/<head>/`) has a
`sym-lib-table` and `fp-lib-table` registering this library under the
nickname `rf_power_meter`, using `${KIPRJMOD}`-relative paths.

3D model paths inside the footprints use `${RFPM_LIB}/3dmodels/...`.
`RFPM_LIB` is a project text variable defined in each `.kicad_pro`
(Project Settings → Text Variables) and points at this directory relative
to that project:

| Project | `RFPM_LIB` |
|---------|------------|
| `main_board/` | `${KIPRJMOD}/../lib` |
| `sensor_heads/<head>/` | `${KIPRJMOD}/../../lib` |

KiCad expands the nested `${KIPRJMOD}` (verified with `kicad-cli pcb
export step` from both depths), so one footprint file serves projects at
any depth. Nothing needs to be configured globally; cloning the repo is
enough.

## Adding a new head project

Copy `sensor_heads/AD8307/sym-lib-table` and `fp-lib-table` into the new
project directory and add the `RFPM_LIB` text variable to its
`.kicad_pro`. Use `rf_power_meter:SMA_132289` for the RF input and
`rf_power_meter:RJ45_WE-615108150221R` for the cable jack.
