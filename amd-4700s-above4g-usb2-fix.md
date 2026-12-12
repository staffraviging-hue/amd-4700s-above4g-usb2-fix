# AMD 4700S (Desktop Kit) — Keep Above 4G Decoding / ReBAR enabled while fixing USB 2.0 (FCH EHCI/OHCI) ACPI breakage

**Audience:** Tech Enclave / AMD 4700S owners running Linux (Arch example below) who lose USB 2.0 when *Above 4G Decoding* (and often ReBAR) is enabled.

This write-up is based on a live, verified fix on an AMD 4700S system (FCH USB controller `1022:7808`, rev 11) using a DSDT override injected into the UKI/initramfs early CPIO.

---

## 1) Symptom & root cause

### Symptom (with Above 4G Decoding enabled)
- USB 2.0 / legacy FCH controllers fail to initialize (EHCI/OHCI).
- Linux logs show ACPI resource parsing failures for the PCI root bridge and then USB controller probe failures:
  - `ACPI BIOS Error (bug): AE_AML_BUFFER_LIMIT, Field [MN8H] at bit offset/length 13216/32 exceeds size of target Buffer (1920 bits) (dsopcode-...)`
  - `ACPI Error: Aborting method \_SB.PCI0._CRS due to previous error (AE_AML_BUFFER_LIMIT)`
  - `ACPI Error: Method execution failed \_SB.PCI0._CRS due to previous error (AE_AML_BUFFER_LIMIT)` (repeated)
  - `ehci-pci 0000:00:13.2: can't derive routing for PCI INT B` / `PCI INT B: no GSI`
  - `ehci-pci 0000:00:13.2: request interrupt -2147483648 failed`
  - `ehci-pci 0000:00:13.2: probe with driver ehci-pci failed with error -107`
  - Same pattern for other FCH USB controllers (`ohci-pci 0000:00:12.0`, `0000:00:13.0`, `0000:00:14.5`, `ehci-pci 0000:00:12.2`).
- `lspci` shows the controller present but unbound/unsuable (example): `Kernel modules: ehci_pci` with **no** `Kernel driver in use`, and `Interrupts: ... IRQ -2147483648`.
- `lsusb -t` shows only xHCI buses (USB 2.0 EHCI/OHCI buses missing).
- The device has no ACPI firmware node linkage because `_CRS` aborted:
  - `/sys/bus/pci/devices/0000:00:13.2/firmware_node` is missing (should resolve under `.../PNP0A08:00/...`).

### Root cause
With Above 4G Decoding enabled, the firmware's `_SB.PCI0._CRS` method populates 64-bit MMIO window descriptors (the `QWordMemory` entries in CRS1/CRS2, e.g. `_Y07` / `_Y0E`) using **split 32-bit fields** and **hardcoded bit offsets** into the resource buffer.

The buggy AML pattern (seen in the stock/affected DSDT) does this:
- Creates `DWordField`s for the low 32 bits (`MN8L/MX8L/LN8L` / `MN9L/...`).
- Creates *another* `DWordField` for the "high" 32 bits (`MN8H/...`) by adding a constant to the `_MIN/_MAX/_LEN` field offset (e.g. `CreateDWordField (CRS1, (0x0670 + 0x20), MN8H)`).

**Why it blows up:** in iASL/AML field semantics, adding `+ 0x20` to a *field object* offset is interpreted as **32 bits** (0x20) in bit-offset arithmetic, and the disassembler/compiler math ends up producing an out-of-bounds bit offset (the observed failure was `bit offset/length 13216/32` against a 1920-bit buffer for `MN8H`). The result is an out-of-bounds field access (`AE_AML_BUFFER_LIMIT`) inside `_CRS`.

Because `_SB.PCI0._CRS` aborts, the kernel cannot evaluate the PCI host bridge resource windows correctly; ACPI PCI routing/device attachment for the FCH USB controllers breaks (no GSI / invalid IRQ, no `firmware_node`, driver probe fails with `-107`). This is why "disable Above 4G Decoding" appears to "fix" USB: it avoids the code path/values that expose the broken 64-bit field math.

> Note: the exact numeric offsets shown by the kernel (`13216/32`, `1920 bits`) come from the broken field math; the important part is the pattern: manual high-dword bit-offset math on a `QWordMemory` descriptor inside `_SB.PCI0._CRS`.

---

## 2) The working fix

Patch the DSDT so the 64-bit MMIO window fields are written as **qwords** (not two dwords with manual offsets), then override the DSDT at boot.

### What to change (in `\_SB.PCI0._CRS`)
There are two `If ((MALH || MALL))` blocks:

1. **CRS1 / `_Y07`** (the 64-bit `QWordMemory` in `CRS1`)
2. **CRS2 / `_Y0E`** (the 64-bit `QWordMemory` in `CRS2`)

Replace the broken `CreateDWordField` + offset math with `CreateQWordField` on `_MIN/_MAX/_LEN` and assemble the 64-bit values from the firmware-provided halves:

```asl
/* CRS1 / _Y07 */
If ((MALH || MALL))
{
    CreateQWordField (CRS1, \_SB.PCI0._Y07._MIN, MIN8)
    CreateQWordField (CRS1, \_SB.PCI0._Y07._MAX, MAX8)
    CreateQWordField (CRS1, \_SB.PCI0._Y07._LEN, LEN8)
    MIN8 = ((ToInteger (MABH) << 0x20) | ToInteger (MABL))
    MAX8 = ((ToInteger (MAMH) << 0x20) | ToInteger (MAML))
    LEN8 = ((ToInteger (MALH) << 0x20) | ToInteger (MALL))
}
```

```asl
/* CRS2 / _Y0E */
If ((MALH || MALL))
{
    CreateQWordField (CRS2, \_SB.PCI0._Y0E._MIN, MIN9)
    CreateQWordField (CRS2, \_SB.PCI0._Y0E._MAX, MAX9)
    CreateQWordField (CRS2, \_SB.PCI0._Y0E._LEN, LEN9)
    MIN9 = ((ToInteger (MABH) << 0x20) | ToInteger (MABL))
    MAX9 = ((ToInteger (MAMH) << 0x20) | ToInteger (MAML))
    LEN9 = ((ToInteger (MALH) << 0x20) | ToInteger (MALL))
}
```

Why this works:
- `CreateQWordField` binds the full 64-bit descriptor field directly (no manual high-dword offset math, no 32/64-bit size mismatch).
- `ToInteger(... ) << 0x20` builds the 64-bit value explicitly from the firmware's high/low halves.
- It preserves the original logic/values (same source fields: `MABH/MABL`, `MAMH/MAML`, `MALH/MALL`).

Also **bump the DSDT OEM Revision** (e.g. stock `0x01072009` -> `0x0107200B`) so ACPICA's table upgrade/override can clearly supersede the firmware table. (On the verified system the fixed table is `DSDT ... OEM Revision 0x0107200B`.)

### How to deliver the fixed table (initramfs / UKI early CPIO)
Linux can override ACPI tables from the **early uncompressed CPIO** if the table is placed at:
```
kernel/firmware/acpi/dsdt.aml
```

On Arch with a UKI (mkinitcpio + UKI), the simplest way is a small mkinitcpio install hook that copies the fixed AML into the early CPIO.

---

## 3) Exact commands (Arch / mkinitcpio / UKI example) & verification

> **Adjust paths for your distro/boot setup.** The commands below match the verified Arch+UKI setup. Do not blindly copy-paste on a different layout.

### 3.1 Prereqs
```bash
sudo pacman -S --needed acpica   # provides iasl
```

### 3.2 Get the DSDT and disassemble
Work on a copy (do not edit files in `/sys/firmware/acpi/tables`):
```bash
mkdir -p /tmp/acpi-fix && cd /tmp/acpi-fix
cp /sys/firmware/acpi/tables/DSDT ./dsdt-orig.aml
# (optional but nice) also grab the signature header for reference:
# acpidump -n DSDT -b > ./dsdt-orig.aml
iasl -d -p ./dsdt-orig ./dsdt-orig.aml
# -> produces dsdt-orig.dsl
```

### 3.3 Patch the DSL
Make two edits in `dsdt-orig.dsl`:

1. **Bump OEM Revision** (DefinitionBlock / header) so the override is clearly newer than stock. Example:
   - change `OEM Revision` / `DefinitionBlock (..., 0x01072009)` to `0x0107200B` (pick a value higher than your firmware's).

2. **Replace the two `If ((MALH || MALL))` blocks** in `\_SB.PCI0._CRS` (the ones touching `_Y07` in `CRS1` and `_Y0E` in `CRS2`) with the two `CreateQWordField` blocks shown in section 2.

Tips for locating them:
```bash
grep -n "_Y07\|_Y0E\|MALH" dsdt-orig.dsl | head
# Look inside Method (_CRS, ...) under \_SB.PCI0 (CRS1 uses _Y07, CRS2 uses _Y0E)
```

A small Python patcher (run after confirming the patterns exist) is fine; the key is the *resulting ASL* (see section 2). Always confirm the replacement was applied to both CRS1 and CRS2.

### 3.4 Compile and sanity-check the AML
```bash
iasl -tc -p ./dsdt-fixed ./dsdt-fixed.dsl
```
Expected:
- `Compilation successful. 0 Errors, ...` (warnings/remarks may remain from the vendor DSDT; that's normal).
- The previous **"ResourceTag larger than Field"** warnings for the `_Y07/_Y0E` qword fields should be gone.

Verify the compiled AML actually contains the clean qword fields (no manual offsets):
```bash
iasl -d -p ./dsdt-verify ./dsdt-fixed.aml
grep -n "CreateQWordField\|13216\|0x0670\|0x0460\|+ 0x20" dsdt-verify.dsl | head
```
You want to see `CreateQWordField (... _Y07._MIN/_MAX/_LEN, MIN8/MAX8/LEN8)` and the `_Y0E` equivalents — and **no** `MN8H`/offset-math leftovers.

### 3.5 Install the AML where the initramfs hook will pick it up
```bash
sudo mkdir -p /usr/local/share/oberon
sudo cp ./dsdt-fixed.aml /usr/local/share/oberon/dsdt.aml
```

### 3.6 mkinitcpio hook to inject into the early CPIO (Arch/UKI)
Create `/etc/initcpio/install/oberon-acpi`:
```bash
#!/bin/bash
build() {
    mkdir -p "$EARLYROOT/kernel/firmware/acpi"
    cp /usr/local/share/oberon/dsdt.aml "$EARLYROOT/kernel/firmware/acpi/dsdt.aml"
}
```
Make it executable and add the hook to `/etc/mkinitcpio.conf` `HOOKS=(...)` (order is not critical; it just needs to run during image build). Example (this system):
```bash
sudo chmod +x /etc/initcpio/install/oberon-acpi
# /etc/mkinitcpio.conf contains (example):
# HOOKS=(base udev autodetect microcode oberon-acpi modconf kms keyboard keymap consolefont block filesystems fsck)
```

### 3.7 Rebuild the UKI / initramfs and reboot
```bash
sudo mkinitcpio -p linux-zen      # or your preset (e.g. linux / linux-lts)
sudo reboot
```
For a UKI, confirm the image was regenerated (mkinitcpio output should show `Creating unified kernel image ... successful`). Optionally confirm the AML is embedded in the UKI:
```bash
sudo grep -aob "dsdt.aml" /boot/EFI/Linux/arch-linux-zen.efi | tail
```

### 3.8 Verification (after reboot, with Above 4G Decoding ENABLED)
Run these checks:

```bash
# 1) DSDT override actually loaded (should show the dsdt.aml from initrd + Table Upgrade + your bumped OEM Revision)
sudo dmesg | grep -iE "ACPI: DSDT|ACPI: Table Upgrade|AE_AML_BUFFER_LIMIT"

# 2) No AE_AML_BUFFER_LIMIT at all
sudo dmesg | grep -i "AE_AML_BUFFER_LIMIT" || echo "OK: no AE_AML_BUFFER_LIMIT"

# 3) Root-bridge firmware node is attached to the FCH USB controller (must resolve under PNP0A08:00)
ls -la /sys/bus/pci/devices/0000:00:13.2/firmware_node

# 4) EHCI/OHCI bound with a real IRQ (not -2147483648 / not missing)
lspci -nnk -s 00:13.2
sudo dmesg | grep -iE "ehci-pci|ohci-pci" | grep -E "00:1(2|3|4)\.|irq|started|probe"

# 5) USB 2.0 buses present
lsusb -t
```

**What "good" looks like (verified on this system):**
- `ACPI: DSDT ACPI table found in initrd [kernel/firmware/acpi/dsdt.aml][0x5ac2]`
- `ACPI: Table Upgrade: override [DSDT-ALASKA-  A M I ]` and `DSDT ... 0107200B ...`
- **No** `AE_AML_BUFFER_LIMIT` lines.
- `.../0000:00:13.2/firmware_node -> ../../LNXSYSTM:00/LNXSYBUS:00/PNP0A08:00/device:24` (under `PNP0A08:00`) ✅
- `00:13.2 ... Kernel driver in use: ehci-pci` and dmesg shows `ehci-pci 0000:00:13.2: irq 17, io mem 0xfd501000` / `USB 2.0 started, EHCI 1.00` (valid IRQ) ✅
- `lsusb -t` shows `ohci-pci`/`ehci-pci` root hubs (USB 2.0 buses) alongside xHCI. ✅
- Above 4G Decoding remains enabled in firmware/boot config (no `pci=realloc`-related ACPI `_CRS` failure; USB routing/resources assigned normally). ✅

---

## 4) Notes / warnings

- **Firmware/ACPI patching carries risk.** A bad DSDT can break boot, power management, PCI routing, sleep, or other devices. Keep a known-good boot entry / recovery path:
  - Keep an unmodified UKI/initramfs + bootloader entry you can select from firmware/boot menu.
  - Keep a live USB handy. Know how to boot with a stock kernel/initramfs that does *not* include the override.
  - Change one thing at a time; keep the original `dsdt-orig.aml`/`.dsl` for reference.
- **This targets a specific bug pattern** (`AE_AML_BUFFER_LIMIT` in `\_SB.PCI0._CRS` caused by broken 64-bit MMIO field math for `_Y07/_Y0E`). If your dmesg shows a different method/field, the same *technique* (use `CreateQWordField` instead of manual high-dword offsets) may apply, but the exact patch locations/fields will differ.
- **Secure Boot:** if Secure Boot is enabled, rebuilding/signing the UKI (and enrolling/using your keys as appropriate) is your responsibility; an unsigned modified UKI may refuse to boot.
- **Distro differences:** the override mechanism is the same (early CPIO `kernel/firmware/acpi/dsdt.aml`), but how you inject it differs (mkinitcpio hook, dracut `acpi_override`/early cpio, Debian initramfs-tools hook, etc.).
- After kernel/firmware updates, re-verify the override still loads (dmesg shows the `Table Upgrade` / your OEM Revision) and that USB 2.0 still enumerates.

---

## Appendix: the core bug pattern (for reference)

Broken (conceptually what the vendor DSDT did): create low dword, then create "high" dword by adding `+ 0x20` to a field-derived offset — which iASL treats as a 32-bit offset, producing an out-of-bounds access (observed as `MN8H ... bit offset/length 13216/32 exceeds ... 1920 bits`).

Fixed: bind the whole qword with `CreateQWordField` against the named `_Y07/_Y0E` `_MIN/_MAX/_LEN` fields and compose the value with `((ToInteger(HI) << 0x20) | ToInteger(LO))`. No manual bit-offset arithmetic, no overflow.  
