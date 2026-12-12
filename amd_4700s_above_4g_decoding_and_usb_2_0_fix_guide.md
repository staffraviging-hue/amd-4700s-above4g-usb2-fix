# AMD 4700S (Desktop Kit): Keep Above 4G Decoding / ReBAR Enabled While Fixing USB 2.0 (FCH EHCI/OHCI) ACPI Breakage

**Audience:** Tech Enclave / AMD 4700S owners running Linux (Arch + UKI example below) who lose USB 2.0 when **Above 4G Decoding** (and often **Resizable BAR**) is enabled.

This write-up documents a verified fix on an AMD 4700S system (FCH USB controller `1022:7808`, rev 11) using a DSDT override injected into the early uncompressed CPIO of the Unified Kernel Image (UKI) / initramfs.

---

## 1) Symptom and Root Cause

### Symptom (with Above 4G Decoding enabled)
* Legacy FCH USB 2.0 controllers (EHCI/OHCI) fail to initialize.
* `dmesg` shows `_CRS` buffer limit errors followed by missing PCI interrupt routing / failed driver probes:
  * `ACPI BIOS Error (bug): AE_AML_BUFFER_LIMIT, Field [MN8H] at bit offset/length 13216/32 exceeds size of target Buffer (1920 bits)`
  * `ACPI Error: Aborting method \_SB.PCI0._CRS due to previous error (AE_AML_BUFFER_LIMIT)`
  * `ACPI Error: Method execution failed \_SB.PCI0._CRS due to previous error (AE_AML_BUFFER_LIMIT)` (repeated)
  * `ehci-pci 0000:00:13.2: can't derive routing for PCI INT B` / `PCI INT B: no GSI`
  * `ehci-pci 0000:00:13.2: request interrupt -2147483648 failed`
  * `ehci-pci 0000:00:13.2: probe with driver ehci-pci failed with error -107`
  * Same pattern across other FCH USB controllers (`ohci-pci 0000:00:12.0`, `0000:00:13.0`, `0000:00:14.5`, `ehci-pci 0000:00:12.2`).
* `lspci -nnk -s 00:13.2` shows `ehci_pci` available (`Kernel modules: ehci_pci`) with **no** `Kernel driver in use` and an invalid IRQ (`-2147483648`).
* `lsusb -t` shows only `xhci_hcd` buses; USB 2.0 EHCI/OHCI buses are missing.
* `/sys/bus/pci/devices/0000:00:13.2/firmware_node` is missing because the aborted `_CRS` prevents the PCI root bridge (`PNP0A08`) from cleanly attaching ACPI companion nodes.

### Root Cause
When Above 4G Decoding is enabled, `\_SB.PCI0._CRS` populates 64-bit MMIO window descriptors (`QWordMemory` entries `_Y07` in `CRS1` and `_Y0E` in `CRS2`) when `MALH || MALL` is non-zero.

In the firmware ASL, high 32-bit fields were written using manual bit-offset math on `CreateDWordField` (such as hardcoded offsets or adding offsets to field tags in `iasl`, where adding `+ 0x20` to a bit-offset tag was multiplied into an out-of-bounds bit offset such as `13216/32` against a `1920`-bit buffer). That triggers `AE_AML_BUFFER_LIMIT` and aborts `\_SB.PCI0._CRS`, breaking ACPI root bridge resource evaluation and GSI routing for FCH USB controllers.

---

## 2) The Working Fix

Instead of split `CreateDWordField` calls with manual bit offsets, use **`CreateQWordField`** directly on `_MIN`, `_MAX`, and `_LEN` for both `_Y07` (`CRS1`) and `_Y0E` (`CRS2`), assembling each 64-bit value with `((ToInteger (<HIGH>) << 0x20) | ToInteger (<LOW>))`:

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

Also bump the DSDT OEM Revision (for example `0x01072009` -> `0x0107200B`) so ACPICA's `ACPI: Table Upgrade` overrides the firmware DSDT, and place the compiled AML at `kernel/firmware/acpi/dsdt.aml` inside the early uncompressed CPIO of your UKI or initramfs.

---

## 3) Copy-and-Paste Commands (Arch + UKI Example)

> **Warning:** Firmware/ACPI patching carries risk. Keep an unmodified fallback UKI/initramfs entry or live USB handy before rebooting. Adjust paths/presets if your setup differs.

### Step 1: Install `iasl` and Disassemble the DSDT

```bash
sudo pacman -S --needed acpica && mkdir -p /tmp/acpi-fix && sudo cp /sys/firmware/acpi/tables/DSDT /tmp/acpi-fix/dsdt-orig.aml && sudo chmod 644 /tmp/acpi-fix/dsdt-orig.aml && iasl -d -p /tmp/acpi-fix/dsdt-orig /tmp/acpi-fix/dsdt-orig.aml
```

### Step 2: Patch OEM Revision and `CreateQWordField` Blocks, Then Compile

```bash
python3 - <<'EOF'
import re

with open("/tmp/acpi-fix/dsdt-orig.dsl", "r") as f:
    dsl = f.read()

# Bump OEM Revision in DefinitionBlock so ACPICA Table Upgrade accepts the override
dsl, rev_count = re.subn(
    r'(DefinitionBlock\s*\([^)]*,\s*0x)[0-9A-Fa-f]{8}(\s*\))',
    lambda m: f"{m.group(1)}{int(m.group(2)[-8:], 16) + 2:08X}{m.group(2)}" if False else m.group(0),
    dsl,
    count=1,
)
if "0x01072009" in dsl:
    dsl = dsl.replace("0x01072009", "0x0107200B", 1)
elif "0x0107200A" in dsl:
    dsl = dsl.replace("0x0107200A", "0x0107200B", 1)

crs1_new = """                    If ((MALH || MALL))
                    {
                        CreateQWordField (CRS1, \\_SB.PCI0._Y07._MIN, MIN8)
                        CreateQWordField (CRS1, \\_SB.PCI0._Y07._MAX, MAX8)
                        CreateQWordField (CRS1, \\_SB.PCI0._Y07._LEN, LEN8)
                        MIN8 = ((ToInteger (MABH) << 0x20) | ToInteger (MABL))
                        MAX8 = ((ToInteger (MAMH) << 0x20) | ToInteger (MAML))
                        LEN8 = ((ToInteger (MALH) << 0x20) | ToInteger (MALL))
                    }"""

crs2_new = """                    If ((MALH || MALL))
                    {
                        CreateQWordField (CRS2, \\_SB.PCI0._Y0E._MIN, MIN9)
                        CreateQWordField (CRS2, \\_SB.PCI0._Y0E._MAX, MAX9)
                        CreateQWordField (CRS2, \\_SB.PCI0._Y0E._LEN, LEN9)
                        MIN9 = ((ToInteger (MABH) << 0x20) | ToInteger (MABL))
                        MAX9 = ((ToInteger (MAMH) << 0x20) | ToInteger (MAML))
                        LEN9 = ((ToInteger (MALH) << 0x20) | ToInteger (MALL))
                    }"""

pattern_crs1 = re.compile(
    r"                    If \(\(MALH \|\| MALL\)\)\s*\{.*?CreateDWordField \(CRS1, \\_SB\.PCI0\._Y07\._MIN, MN8L\).*?LN8H = MALH.*?\n                    \}",
    re.DOTALL,
)
pattern_crs2 = re.compile(
    r"                    If \(\(MALH \|\| MALL\)\)\s*\{.*?CreateDWordField \(CRS2, \\_SB\.PCI0\._Y0E\._MIN, MN9L\).*?LN9H = MALH.*?\n                    \}",
    re.DOTALL,
)

dsl, c1 = pattern_crs1.subn(crs1_new, dsl, count=1)
dsl, c2 = pattern_crs2.subn(crs2_new, dsl, count=1)
assert c1 == 1 and c2 == 1, f"Unexpected match counts: CRS1={c1}, CRS2={c2}"

with open("/tmp/acpi-fix/dsdt-fixed.dsl", "w") as f:
    f.write(dsl)
print("Wrote /tmp/acpi-fix/dsdt-fixed.dsl")
EOF
iasl -tc -p /tmp/acpi-fix/dsdt-fixed /tmp/acpi-fix/dsdt-fixed.dsl && iasl -d -p /tmp/acpi-fix/dsdt-verify /tmp/acpi-fix/dsdt-fixed.aml && grep -n "CreateQWordField\|MIN8\|MAX8\|LEN8\|MIN9\|MAX9\|LEN9" /tmp/acpi-fix/dsdt-verify.dsl
```

### Step 3: Install DSDT, Add `mkinitcpio` Hook, Rebuild UKI, and Reboot

```bash
sudo mkdir -p /usr/local/share/oberon && sudo cp /tmp/acpi-fix/dsdt-fixed.aml /usr/local/share/oberon/dsdt.aml && sudo tee /etc/initcpio/install/oberon-acpi >/dev/null <<'EOF' && sudo chmod +x /etc/initcpio/install/oberon-acpi && sudo mkinitcpio -p linux-zen && sudo grep -aob "dsdt.aml" /boot/EFI/Linux/arch-linux-zen.efi | tail
#!/bin/bash
build() {
    mkdir -p "$EARLYROOT/kernel/firmware/acpi"
    cp /usr/local/share/oberon/dsdt.aml "$EARLYROOT/kernel/firmware/acpi/dsdt.aml"
}
EOF
```

Make sure `oberon-acpi` is included in `HOOKS=(...)` in `/etc/mkinitcpio.conf`, then reboot when ready:

```bash
sudo systemctl reboot
```

### Step 4: Post-Reboot Verification (With Above 4G Decoding Enabled)

```bash
sudo dmesg | grep -iE "ACPI: DSDT|ACPI: Table Upgrade|AE_AML_BUFFER_LIMIT|ehci-pci|ohci-pci" && ls -la /sys/bus/pci/devices/0000:00:13.2/firmware_node && lspci -nnk -s 00:13.2 && lsusb -t
```

Expected output after reboot:
* `ACPI: DSDT ACPI table found in initrd [kernel/firmware/acpi/dsdt.aml]...` and `ACPI: Table Upgrade: override ...` with **zero** `AE_AML_BUFFER_LIMIT` messages.
* `/sys/bus/pci/devices/0000:00:13.2/firmware_node` resolves under `.../PNP0A08:00/...`.
* `00:13.2` shows `Kernel driver in use: ehci-pci` with a valid IRQ (such as `irq 17`), and `lsusb -t` shows EHCI/OHCI USB 2.0 buses alongside xHCI with Above 4G Decoding enabled.