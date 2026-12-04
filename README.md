# ZEPHYR's Pearl GPU Miner

A GPU miner for **Pearl (PRL)** on AMD Radeon RDNA 4, RDNA 3 and RDNA 3.5 graphics, for Linux and Windows.

- **Download:** [Releases page](../../releases/latest)
- **Dev fee:** 1.5%. The miner mines for the developer for 54 seconds of every hour, after a 2-minute warm-up.
- **Closed source:** this repository holds only the release downloads and documentation.

## Benchmarks (one RX 9070 XT)

| Profile | Hashrate | Board power | Efficiency | Settings |
|---|---|---|---|---|
| Stock | 145.0 TH/s | 340 W | 0.426 TH/W | Default clocks and voltage |
| 240 W efficiency | 140.0 TH/s | 240 W | 0.583 TH/W | +120 MHz GPU, −120 mV |
| 280 W sweet spot | 152.0 TH/s | 280 W | 0.543 TH/W | +120 MHz GPU, −120 mV |
| 340 W tuned | 161.0 TH/s | 340 W | 0.474 TH/W | +120 MHz GPU, −120 mV |
| 374 W tuned | 165.1 TH/s | 374 W | 0.441 TH/W | +120 MHz GPU, −120 mV |
| **Maximum** | **170 TH/s** | 374 W | 0.455 TH/W | Maximum overclock and undervolt |

The miner does not change clocks, voltage, power limit or fan speed. Set those yourself, for example in
AMD Adrenalin on Windows or with LACT / CoreCtrl on Linux. Results vary with the card, cooling and silicon.

The tuned profiles above use deliberately conservative settings, chosen for long-term stability. Depending on the
silicon, many cards tolerate a deeper undervolt, which can raise efficiency and hashrate further. Lower the voltage
offset in small steps and confirm stability, with no rejected shares, before mining unattended.

## Supported GPUs

| Architecture | GPUs |
|---|---|
| RDNA 4 | Radeon RX 9070 XT, RX 9070, RX 9070 GRE, Radeon AI PRO R9700 (gfx1201); RX 9060 XT, RX 9060, RX 9050 (gfx1200) |
| RDNA 3 | Radeon RX 7900 / 7800 / 7700 / 7600 series (gfx1100, gfx1101, gfx1102); Radeon 780M / 760M integrated (gfx1103) |
| RDNA 3.5 | Ryzen AI 300 series (gfx1150), Ryzen AI Max series (gfx1151) |

Pearl certificate versions v1, v2 and v3 are supported. If the network moves to a version the miner doesn't
support, the miner pauses instead of sending invalid shares.

## Quick start

### Linux (64-bit, e.g. Ubuntu 24.04 / 26.04)

The AMD ROCm runtime is bundled: you don't need to install ROCm or Docker.

```bash
sudo usermod -aG render,video $USER      # one time; then log out and back in
tar -xzf ZEPHYRs-Pearl-Miner-v1.0.0-Linux-x64-fee1.5.tar.gz
cd ZEPHYRs-Pearl-Miner-v1.0.0-Linux-x64-fee1.5
nano start_miner.sh                      # set WALLET to your own prl1... address
./start_miner.sh
```

Requirements: the standard `amdgpu` kernel driver and OpenSSL 3 (preinstalled on current Ubuntu).

### Windows 10 / 11 (64-bit)

1. Install a current **AMD Software: Adrenalin Edition** driver. It provides the HIP runtime
   (`amdhip64_7.dll`); the AMD HIP SDK is not needed.
2. Extract `ZEPHYRs-Pearl-Miner-v1.0.0-Windows-x64-fee1.5.zip`.
3. Open `start_miner.bat` in Notepad and set `WALLET` to your own `prl1...` address.
4. Double-click `start_miner.bat`.

### Testing without a wallet

The start scripts ship with a preset wallet, so you can run them without editing and see your hashrate
straight away. While the preset is in use, the miner shows a **TEST MODE** warning: everything mined with
the preset goes to the developer, not to you. Set `WALLET` to your own address to keep your rewards.

### Command line

The start scripts use HeroMiners by default. Any Pearl stratum pool works:

```
zephyr-pearl-miner live -o stratum+ssl://de.pearl.herominers.com:1200 \
    -o2 stratum+ssl://fi.pearl.herominers.com:1200 -u YOUR_PRL_WALLET.rig1 -p x \
    --max-temp 100 --api-port 4067
```

`zephyr-pearl-miner --help` lists all options.

## Features

- Stratum pools over SSL or plain TCP, with backup pools (`-o2`, repeatable).
- Multiple GPUs (`-d 0,1` or `all`).
- Temperature protection: a GPU is paused when its hotspot reaches `--max-temp` (default 100 °C in the start
  scripts) and resumes 5 °C below it.
- JSON stats API at `http://127.0.0.1:4067/api/v1/stats`: hashrate, shares, temperatures, power, clocks and fan.
- Self-checks: `zephyr-pearl-miner verify-seal` checks the binary is unmodified, and `zephyr-pearl-miner kcheck`
  tests the GPU kernels.

## Verifying downloads

Each release lists SHA-256 checksums for its downloads. Each package also has a `SHA256SUMS.txt` for the files
inside it:

```bash
sha256sum -c SHA256SUMS.txt
```

## Feedback

Report problems, pool compatibility results and hashrates for other GPUs in [Issues](../../issues).
Please include your GPU, OS, driver version and the miner's startup output.

## License

Free to use for mining. The miner itself is proprietary and closed source: modifying it, reverse engineering
it or bypassing the developer fee is not allowed. See [LICENSE](LICENSE), also included in every download as
`LICENSE.txt`.
Bundled third-party runtimes (AMD ROCm on Linux, OpenSSL and the Microsoft Visual C++ runtime on Windows)
keep their own licenses, listed in each package's `licenses` folder.
