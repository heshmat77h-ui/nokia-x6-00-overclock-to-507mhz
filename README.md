# nokia-x6-00-overclock-to-507mhz
overclock and more powerful 
# OverDrive-X6 — Nokia X6 CPU Overclock (434–507 MHz)

CPU overclocking utility and kernel-level PLL / DVFS patcher for **Nokia X6** (S60 5th Edition / Symbian^1).

## Frequency Levels
Stock Nokia X6 runs at **434 MHz** (`N = 9`, `M = 113`). OverDrive-X6 provides 5 safe frequency steps with single-step PLL ramping (`+3.84 MHz` per step) and PLL lock verification:

| Level | `K` | `M` | Frequency |
| :---: | :---: | :---: | :---: |
| 1 (Stock) | `0` | `113` | **434 MHz** |
| 2 | `5` | `118` | **453 MHz** |
| 3 | `10` | `123` | **472 MHz** |
| 4 | `15` | `128` | **492 MHz** |
| 5 (Max) | `19` | `132` | **507 MHz** |

## Benchmark Results (Nokia X6-00 — 434 MHz vs 508 MHz)
Measured with `texbench` (`AUTO9`, Fast3D enabled):

| Mode | Stock 434 MHz | Overclock 508 MHz | FPS Gain |
| :--- | :---: | :---: | :---: |
| `Tex=NEAR / Shade=FLAT` | 13.6 FPS (72 ms) | 15.1 FPS (65 ms) | **+11.0%** |
| `Tex=LIN / Shade=FLAT` | 14.6 FPS (68 ms) | 15.9 FPS (62 ms) | **+8.9%** |
| `Tex=MIP / Shade=FLAT` | 14.2 FPS (69 ms) | 16.0 FPS (62 ms) | **+12.7%** |
| `Tex=NEAR / Shade=SHADE` | 14.9 FPS (66 ms) | 15.8 FPS (63 ms) | **+6.0%** |
| `Tex=LIN / Shade=SHADE` | 13.5 FPS (73 ms) | 15.2 FPS (65 ms) | **+12.6%** |
| `Tex=MIP / Shade=SHADE` | 15.2 FPS (65 ms) | 16.7 FPS (59 ms) | **+9.9%** |
| `Tex=NEAR / Shade=SHD+BLND` | 8.6 FPS (116 ms) | 9.2 FPS (108 ms) | **+7.0%** |
| `Tex=LIN / Shade=SHD+BLND` | 8.4 FPS (117 ms) | 10.2 FPS (97 ms) | **+21.4%** |
| `Tex=MIP / Shade=SHD+BLND` | 8.9 FPS (111 ms) | 10.6 FPS (94 ms) | **+19.1%** |

## Key Features
- **OS DVFS Persistence**: Patches `PowerResourceManager.dll` top-state (`0x800aac8c`) in ROM shadow memory so Symbian OS DVFS keeps the selected clock speed instead of resetting back to 434 MHz.
- **Smooth PLL Ramping**: Steps `M` by `+1` (`+3.84 MHz`) at a time and verifies PLL lock (`0xC6032D2C` bit 4) at each step.
- **Auto-Apply on Boot**: Includes `E72OcBoot.exe` (`0xE0A1D4C5`) to automatically restore the saved clock level on device startup.
- **HAL CPU Speed Sync**: Updates `HALData::ECPUSpeed` so system monitors and benchmarks report the active frequency accurately.
- **Clean Rollback**: Selecting stock **434 MHz** (`K = 0`) restores the original `PowerResourceManager.dll` instructions and frees the ROM shadow page.

## Building (Symbian S60 5th Edition SDK)
Run `build_x6oc.bat` from the Symbian S60 5th Edition SDK command prompt:
```bat
build_x6oc.bat
```
This compiles `E72Oc.exe` and `E72OcBoot.exe`, packages `sis/E72Oc_build.pkg`, and signs the `.sisx` installer.

## Requirements & Disclaimer
- Requires a **hacked Nokia X6** (ROMPatcher+ / InstallServer) or self-signed/dev-cert installation with required capabilities.
- Overclocking operates hardware outside official specifications—use at your own risk.

## License
See [LICENSE](LICENSE).
