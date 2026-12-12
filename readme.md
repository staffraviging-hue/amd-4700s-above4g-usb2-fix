# AMD 4700S Above 4G Decoding and USB 2.0 Fix

Guides and notes for keeping **Above 4G Decoding** (and **Resizable BAR**) enabled on AMD 4700S desktop kit systems running Linux without losing legacy FCH USB 2.0 (`EHCI` / `OHCI`) controllers.

## What Is in This Repository

* **`amd-4700s-above4g-usb2-fix.md`**: Detailed technical write-up covering the `AE_AML_BUFFER_LIMIT` failure in `\_SB.PCI0._CRS`, why 64-bit MMIO descriptor field math breaks USB 2.0 controller routing and `firmware_node` linkage, how the `CreateQWordField` DSDT override fixes it, Arch/UKI example steps, verification checks, and recovery precautions.
* **`amd_4700s_above_4g_decoding_and_usb_2_0_fix_guide.md`**: Streamlined copy-and-paste command walkthrough for disassembling, patching, compiling, embedding `dsdt.aml` into the early CPIO, and verifying the fix after reboot.

## Warning

Patching ACPI tables and modifying boot images carries real risk, including unbootable entries or broken hardware initialization. Always keep a known-good fallback boot entry or recovery media available before rebooting with a custom DSDT override.
