# Emerson Arcadia 2001 for KriSTer (AMD Kria KV260)

KV260 port of **Emerson Arcadia 2001** (`arcadia`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Console
- **Status:** **PORTED + VERILATOR SV-LINT PASS (pending morning Vivado .bit.bin & KV260 HDMI test)**
- **Port Notes:** Fixed mixed-language ioctl_index[7:0] width mismatch & ADC_BUS inout.
- **Live HDMI Test:** Pending morning KV260 hardware validation with real game ROMs *(no ROMs or BIOS files are included in this repository)*

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Arcadia_MiSTer](https://github.com/MiSTer-devel/Arcadia_MiSTer)
- **Upstream Commit:** `b18a02f43b11`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_arcadia_kv260.tcl`), drop-in core manifest (`arcadia.kvcore`), and `manifest.json`

## Building

```bash
git clone https://github.com/KriSTer-devel/Template_KriSTer.git
git clone https://github.com/KriSTer-devel/Arcadia_KriSTer.git
git clone https://github.com/MiSTer-devel/Arcadia_MiSTer.git Arcadia_KriSTer/upstream && git -C Arcadia_KriSTer/upstream checkout b18a02f43b11
export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
export UPSTREAM_CORE_DIR="$(pwd)/Arcadia_KriSTer/upstream"
vivado -mode batch -stack 2000 -source Arcadia_KriSTer/kv260/build_arcadia_kv260.tcl -tclargs --jobs 4
```

## License & Media Policy

This repository contains **source code only**. Zero copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here.
