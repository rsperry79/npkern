# npkern — USAGE

## Purpose

npkern provides small SH2 machine-code kernels that nisprog uploads into
ECU RAM via the K-line diagnostic session. Once running in RAM, a kernel
takes over comms and enables fast ROM dump and block-erase/write operations
that are not available through standard OBD-II services.

Kernels are loaded with nisprog's `runkernel` command and stopped with
`stopkernel` (which restarts the ECU).

**You do not run these `.bin` files directly.** They are uploaded by
nisprog at runtime.

---

## Kernel Binaries

### `npk_SH7051.bin`

**CPU:** Renesas SH7051  
**Use for:** Nissan ECUs built on the SH7051 core. Smaller flash capacity
(typically 256 KB ROMs). Less common in the Nissan tuning space.

**Load command:**
```
runkernel path\to\npkern\npk_SH7051.bin
```

---

### `npk_SH7055_18.bin`

**CPU:** Renesas SH7055, 1.8 MB internal flash variant  
**Use for:** MEC07-series Nissan ECUs with 512 KB ROM images. This is the
correct kernel for the **VG33E NA** (MEC07-370 C1) and similar ECUs.

**Load command:**
```
runkernel path\to\npkern\npk_SH7055_18.bin
```

> ℹ This project's primary NA ECU (23710-6S710 / MEC07-370 C1) uses this
> kernel. ROM is 512 KB; `setdev 7055` in nisprog before loading.

---

### `npk_SH7055_35.bin`

**CPU:** Renesas SH7055, 3.5 MB internal flash variant  
**Use for:** MEC07-series Nissan ECUs with larger flash. This covers the
**VG33ER SC** (MEC07-390 A1) and other higher-capacity SH7055 variants.

**Load command:**
```
runkernel path\to\npkern\npk_SH7055_35.bin
```

> ℹ This project's SC ECU (23710-6S610 / MEC07-390 A1) uses this kernel.

---

### `npk_SH7058.bin`

**CPU:** Renesas SH7058  
**Use for:** Later Nissan ECUs with SH7058 core. Larger ROM (typically
1 MB+). Common in VQ-series and later Nissan applications.

**Load command:**
```
runkernel path\to\npkern\npk_SH7058.bin
```

---

### `ssmk_SH7055_18.bin`

**CPU:** Renesas SH7055, 1.8 MB variant  
**Protocol:** Subaru SSM (Select Monitor)  
**Use for:** Subaru ECUs on SH7055 using the SSM diagnostic protocol
instead of Nissan's KWP2000. Use with `ssmprog.ini` and the SSM session
flow in nisprog.

**Load command:**
```
runkernel path\to\npkern\ssmk_SH7055_18.bin
```

> ⚠ Do not load an SSM kernel into a Nissan ECU. Protocol mismatch will
> cause communication failure; the kernel will be unreachable and the ECU
> will need a power cycle to recover.

---

### `ssmk_SH7058.bin`

**CPU:** Renesas SH7058  
**Protocol:** Subaru SSM  
**Use for:** Subaru ECUs on SH7058 core using SSM protocol.

**Load command:**
```
runkernel path\to\npkern\ssmk_SH7058.bin
```

---

## Selecting the Right Kernel

| ECU / ROM | CPU | Kernel |
|-----------|-----|--------|
| MEC07-370 C1 (VG33E NA, 512 KB) | SH7055 1.8 MB | `npk_SH7055_18.bin` |
| MEC07-390 A1 (VG33ER SC, 512 KB) | SH7055 3.5 MB | `npk_SH7055_35.bin` |
| SH7058-based Nissan ECUs (1 MB+) | SH7058 | `npk_SH7058.bin` |
| SH7051-based Nissan ECUs | SH7051 | `npk_SH7051.bin` |
| Subaru SH7055 SSM ECUs | SH7055 1.8 MB | `ssmk_SH7055_18.bin` |
| Subaru SH7058 SSM ECUs | SH7058 | `ssmk_SH7058.bin` |

Use `nisrom` (from nissutils) or `python ECU-Toolkit/tools/identify.py` on
the ROM binary to confirm CPU type before choosing a kernel.

---

## AI Summary & Gotchas

**For AI assistants working with npkern:**

- These are **raw SH2 machine-code binaries**, not scripts or executables for
  the host PC. They are uploaded into ECU RAM by nisprog's `runkernel` command
  and execute on the ECU's CPU.
- **Choosing the wrong kernel is recoverable** (power cycle the ECU) as long
  as the upload itself didn't corrupt RAM state. The ECU will simply fail to
  communicate at kernel speed and nisprog will time out.
- **The `_18` vs `_35` suffix on SH7055 kernels** refers to internal flash
  capacity (1.8 MB vs 3.5 MB), NOT ROM dump size. Both MEC07 ECUs in this
  project have 512 KB ROM images but differ in internal flash size — use
  `identify.py` or `nisrom` output to confirm.
- **SSM kernels (`ssmk_*`) are for Subaru only.** Loading one into a Nissan
  ECU is harmless (it will run but nisprog will not be able to communicate
  with it using the Nissan protocol) — power cycle to recover.
- **`stopkernel` = ECU restart.** Self-learn data (idle, LTFT, knock) will be
  lost. Plan a relearn drive after any flash session.
- **Do not power off the ECU while a kernel is running** unless absolutely
  necessary. If nisprog crashes, reconnect at `set speed 62500` — the kernel
  continues running in RAM as long as power is maintained.
- Precompiled bins in `precompiled/` may lag behind the latest source. Build
  from source with `bash build_npkern.sh --from-source` if you need the
  latest fixes (requires `sh-elf-gcc` cross-compiler).
