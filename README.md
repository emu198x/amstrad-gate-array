# amstrad-gate-array

The Amstrad Gate Array (40007 and 40010): the CPC's video, palette and
ROM-paging chip, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-amstrad-gate-array`](https://github.com/emu198x/amstrad-gate-array/tree/main/crates/emu198x-amstrad-gate-array) | [crates.io](https://crates.io/crates/emu198x-amstrad-gate-array) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Amstrad CPC machines use it.

## What it models

The machine steps the chip on the master clock. It owns no bus and makes no
callbacks: the machine reads and drives its pins between ticks.

- **Video mode and pixel decode:** turns a display byte into pen numbers, in
  all four modes, including the undocumented mode 3.
- **Palette:** 16 pens and a border, each holding a 5-bit hardware colour
  code. The 32 codes give 27 distinct colours.
- **Interrupts:** a 6-bit counter of CRTC HSyncs that raises `/INT` at 52,
  with the VSync resynchronisation that keeps interrupts locked to the frame.
- **ROM paging:** it holds the upper and lower ROM bits, which share a
  register with the video mode, and does nothing with them but expose them.
- **`/WAIT`:** only the pin's shape, as `wait_asserted`. The machine owns the
  phase counter and drives the pin.

RAM banking is not this chip. On the 6128 it is the PAL, and the crate
ignores that register value.

The source gives part 40007 for the CPC464 and 40010 for the 664 and 6128. It
models one chip and does not distinguish them. It does not say whether they
differ, and I have not checked.

## Using it

```rust
use emu198x_amstrad_gate_array::GateArray;

let mut gate_array = GateArray::new();

// PENR selects pen 1, then INKR gives it hardware colour 11.
gate_array.write(0b0000_0001);
gate_array.write(0b0100_1011);

// RMR: mode 2 with both ROMs left paged in.
gate_array.write(0b1000_0010);

// Pen 1 is the first pixel of a byte whose top bit is set.
let mut pixels = [0u8; 8];
gate_array.decode_byte(0b1000_0000, &mut pixels);
```

The [API documentation](https://docs.rs/emu198x-amstrad-gate-array) is on
docs.rs.

## How it is checked

Each row is a group of unit tests in
[`src/lib.rs`](https://github.com/emu198x/amstrad-gate-array/blob/main/crates/emu198x-amstrad-gate-array/src/lib.rs).
The tests do not name a source themselves. The module documentation says where
the register decode and the palette came from.

| Area | Checked against |
|---|---|
| Register decode on bits 7-6, reset state | The module documentation says the decode was verified against MAME's `amstrad_GateArray_write`. MAME is an implementation, not a measurement of hardware |
| Palette | The module documentation says the table is taken from MAME's `amstrad_palette`. The tests check that it holds 27 distinct colours, each channel at one of three levels |
| Video modes and pixel decode | The resolutions and bit layouts the tests state. No source is named |
| Interrupt counter, acknowledge, VSync resynchronisation | The rules the tests state. The `>= 32` rule follows MAME and Arnold; see below |
| `/WAIT` | No test in this crate. The doc comment says SHAKER's interrupt measurements fix `WAIT_FREE_TSTATE` to 2 or 3 |

No test here compares the crate with a recording from a real CPC.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aamstrad-gate-array),
where this chip's issues carry the `chip:amstrad-gate-array` label. This list
was last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **The VSync interrupt rule.** If the counter has reached 32 or more when a
  VSync resynchronisation fires, the crate raises an interrupt. MAME and
  Arnold do this. The Grimware wiki says the opposite. I followed the two
  implementations because the mechanism only makes sense that way round. The
  source says to recheck against real hardware if CPC software disagrees.
- **Which T-state is free of `/WAIT`.** The Compendium does not say. SHAKER's
  interrupt measurements match at T-states 2 and 3 and not at 0 or 1. Nothing
  measured so far separates 2 from 3, so the crate uses 2.
- **`/WAIT` and interrupt timing in a whole machine.** The wait grid and the
  interrupt acknowledge timing have not been qualified against a
  hardware-derived trace of mixed instructions.
  ([emu198x#2532](https://github.com/emu198x/emu198x/issues/2532))

## Not modelled

- **The CPC Plus and GX4000 ASIC.** The AMS40489 replaces this chip and is a
  different chip. Its 4096-colour palette, sprites, programmable raster
  interrupts, DMA sound, split screen and soft scroll are absent.
  ([emu198x#2532](https://github.com/emu198x/emu198x/issues/2532))

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the CPC model and Gate Array part number,
include the program or register sequence, and say what real hardware does and
how you know: a manual page, a recording, or a test from a suite such as
SHAKER.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/amstrad-gate-array/blob/main/crates/emu198x-amstrad-gate-array/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
