# Trine for OP-XY

![Trine M3 filter sweep and K2 setup animation](docs/trine.gif)

Trine is a three-band, note-following instrument filter for the Teenage Engineering OP-XY. This repository contains the source, display assets, and build wrapper for Open-XY.

Select **trine** with Shift + M3 on an instrument track. The three ringing bands follow the played note. The upper two bands default to +4 and +7 semitones. Turn setup K3 down one semitone for a minor triad.

| Encoder | Turn on M3 | Turn in setup | Press in setup |
|---|---|---|---|
| K1 | Cutoff | Cycle the five exciters | |
| K2 | Resonance | Exciter blend | Return to M3 |
| K3 | Filter shape | Band 1 offset | Wide / Bypass |
| K4 | Decay | Band 2 offset | Resonator / Whole |

Press K2 on M3 to open setup. The four circle shades identify the knobs, darkest to lightest. Parentheses indicate a press.

The main graph follows the sweep before the exciter, ringing, and output gain. Its badge shows resonance on a 0–99 scale and follows the sweep frequency. The small value inside the lower-right corner shows decay in milliseconds, or Off.

Setup K1 cycles Crossing Pulse, Sub-Octave, Wave Folder, Modulo Wrap, and 1-bit Delta-Sigma in either direction. The selected logo lights up. K2 controls the blend in 1% steps. Its symbol brightens across 17 shades. Both band offsets range from −24 to +24 semitones. K4 on M3 gives Off and 150–1,300 ms of decay.

Wide sends all ringing through the sweep. Bypass sends 25% around it. Resonator applies the exciter at the bank input. Whole applies it before the direct and bank paths split.

New projects start with Crossing Pulse and zero blend. Older saved Clean and Octave Doubler settings keep their sound and show five dim logos until you turn setup K1. The setup belongs to the track and pattern. Keep the project’s .xy and .oxy files together.

## SDK 1.46 source

**[Download the SDK 1.46 source ZIP](https://github.com/erhenius/OP-XY-TRINE/raw/refs/heads/main/release/Trine-SDK1.46.zip)** · [Open-XY v0.0.8.5](https://github.com/etcetc000/open-xy/tree/v0.0.8.5) · OP-XY OS 1.2.1

The host checks passed. The Linux Blackfin development build matched a fresh rebuild. Hardware testing is pending. This package contains source code. Supply your own stock OS for the build.

This branch pins [Open-XY 0.0.8.5](https://github.com/etcetc000/open-xy/tree/v0.0.8.5) at `2c4c7f42`. Trine and Septet use the same [instrument filter patch](integration/sdk-1.46/instrument-filters.patch). Apply it once for a combined checkout. Trine uses filter 11 and Septet uses filter 7 in the default layout. Each reserves 768 bytes in the project companion. The host checks cover the menu, display allocation, generated adapters and DSP. Project copy and reopen, step locks, drum routing and on-device timing still need verification on this revision. The earlier archives and collection results refer to their original SDKs.

**Earlier SDK 1.42 collection.** The Open-XY 0.0.8 collection for OP-XY OS 1.2.1 includes Trine as `m3probe`. A fresh build reproduced the baseline firmware digest. For a standalone build, use this repository’s documented SDK requirements. [Collection build and verification](https://github.com/erhenius/OP-XY-Mic-Trigger/blob/c6eddfa88a5ca1095d13f3c20a773ff55aa68e36/docs/BUILDING.md#sdk-142-collection-build)

## Build firmware

You need Git, Python 3.11 or newer, the Open-XY Blackfin toolchain, and an exact stock OP-XY OS 1.2.1 `os.ldr` copied from your own device. Follow the stock OS extraction steps in the [Open-XY build guide][build]. Keep the image outside the repository. Its SHA-256 is `60358afdaa9b58ed40411602f6d5d4e1e3e02553ff2da7e25038e71dd002b52f`.

### Build with TE Builder

To package this branch for TE Builder, generate and verify a separate source ZIP. The [earlier release](release/Trine-sdk-1.17-rc4.zip) uses SDK 1.17. The machine retains its original source version for project compatibility.

```sh
python3 package_manager.py release/Trine-SDK1.46.zip
python3 package_manager.py release/Trine-SDK1.46.zip --check
```

### Prepare the SDK

Run these commands from your Trine checkout on Apple silicon macOS. Use `py -3` in place of `python3` on Windows. On Linux x86-64, follow the [SDK toolchain build instructions][linux] to populate `local/toolchain` instead of using `toolchain fetch`.

```sh
git clone https://github.com/etcetc000/open-xy.git ../open-xy-sdk
git -C ../open-xy-sdk checkout --detach 2c4c7f426c7e9ca7e0c123f6551c1a3f0d4053ae
python3 ../open-xy-sdk/sdk.py toolchain fetch
```

For host verification, apply the patch to an unused checkout at the pinned revision. The build wrapper below creates a separate checkout and applies the patch itself.

```sh
git -C ../open-xy-sdk apply "$PWD/integration/sdk-1.46/instrument-filters.patch"
python3 verify.py ../open-xy-sdk
python3 ../open-xy-sdk/sdk.py test --machine "$PWD/m3probe" --no-cpu
```

If you already have a prepared SDK, use its path in the build command. Trine applies its integration patches to a temporary checkout at the pinned revision. The prepared SDK stays intact. Pass `--tools` to use a toolchain bundle in a different location.

### Run the build

Adjust the stock image path to your own copy. Choose a new output directory for each build.

```sh
python3 build.py --sdk ../open-xy-sdk --stock-os "$HOME/Downloads/os.ldr" --out ../trine-build-01
```

On Windows PowerShell, use `"$env:USERPROFILE/Downloads/os.ldr"` for that path. The installable files go into `../trine-build-01/candidate/`.

### Install on the XY

Follow the [Open-XY installation guide][install] for MTP setup and host dependencies. On macOS, use **Dev Menu → MTP file transfer (mac)** and install `libusb` if needed. With the device in transfer mode, stage the complete candidate so the catalog and both displays go with the OS.

```sh
python3 ../open-xy-sdk/sdk.py device push ../trine-build-01/candidate
```

After the transfer reports **PASS**, exit MTP. With the OP-XY on power, choose **Write OS to boot partition** and wait for **firmware written ok!** before power-cycling. Open **Shift + M3** on an instrument track and select **trine**.

Trine RC4 and Septet 0.1.2 passed a hardware check together on an OP-XY. On Drumline and a second drum machine, the picker stayed responsive while previewing each filter, playing a note and switching away.

## Hardware check

Sweep cutoff and resonance together across the range. Check the badge at both ends and the decay readout at Off and 1,300 ms. Press K2. Turn K1 through all five logos and sweep K2 from dark gray to white. Adjust both intervals, press K3 and K4, then save and reload the project to confirm the selected settings.


## Upstream attribution

Trine builds against the [Open-XY SDK][sdk]. The patch modifies SDK code covered by the upstream MIT notice in [LICENSE-OPEN-XY](LICENSE-OPEN-XY).

[sdk]: https://github.com/etcetc000/open-xy
[build]: https://github.com/etcetc000/open-xy/blob/2c4c7f426c7e9ca7e0c123f6551c1a3f0d4053ae/docs/build.md#2-copy-the-os-from-your-op-xy
[linux]: https://github.com/etcetc000/open-xy/blob/2c4c7f426c7e9ca7e0c123f6551c1a3f0d4053ae/docs/build.md#on-linux
[install]: https://github.com/etcetc000/open-xy/blob/2c4c7f426c7e9ca7e0c123f6551c1a3f0d4053ae/docs/build.md#5-install
