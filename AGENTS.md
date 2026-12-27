# AGENTS.md — UniXNU-liuqin

Device repository for Xiaomi Pad 6 Pro (`liuqin`, SM8475, **8GB + 256GB default SKU**, adaptable to **12GB** RAM and **128GB / 512GB** storage) following official UniXNU Format 2 (`UniXNU-sheng` architecture).

## Rules

- **Non-destructive testing only**: Keep all AI/automated bring-up tests pure-RAM (`fastboot boot` only). Never flash `boot_a`, `vendor_boot`, `uefi`, or `xbl` automatically — flashing `boot_a` is strictly a manual step for human users after verifying a build cleanly in RAM (see `GUIDE.md` Step 5).
- **Coupled 12GB memory map**: Never hand-edit only one memory-map file; 8GB vs 12GB is coupled across `board.toml`, `dts/liuqin.dts`, and `MemoryMapLib.c` (use `git revert 88c8612`).
- **`kernel_args` budget & protected flags**: Keep `board.toml` `kernel_args` under the **`980`-byte** safe budget (see commit `053dd93`). Never remove `ir3-debug=noaliastex`, `gpu-prime=0`, or `touch-fw=0/1`; never add or modify `log-reserve` (defaults to 1024 MiB in `NativeUfs.cpp`), `log=`, or `data-persist`.
- **128GB / 512GB Data seed**: `scripts/build-liuqin-data-seed.py` ignores `board.toml`'s `data_gib`; any non-256GB adaptation must also update `--gib` and the cache key/dir in `.github/workflows/macos-build.yml` (and `codemagic.yaml` if used).
- Keep SoC-wide register maps and XNU patches in `UniXNU-sm8475-common`, never duplicated here.
- Keep `LIUQIN_VENDOR_HW = 0` for HyperOS compatibility until matching stock UEFI modules are explicitly verified.
- `porting.toml` is currently kept as the historical 12GB+512GB bring-up baseline; if updated with new hardware evidence, verify with `python3 ../UniXNU/scripts/porting-record.py check --device .`.
