中文版：[README.md](README.md)

# Native 5 GHz Wi-Fi Unlock on the Sony ZV-1 (Firmware 2.01)

On a China-market Sony ZV-1 running firmware 2.01, changing 1 byte, updating 3 internal attributes, and invalidating the warm-boot snapshot unhides the native "Band" menu item, allowing 5 GHz to be selected directly in Wi-Fi Settings. This document records the exact parameters, commands, and verification checks for every step.

**Scope: verified ONLY on the China-market ZV-1 running firmware 2.01 (internal version `29114_04.2021031701`).** File offsets and factory attribute values differ across models, regions, and firmware versions—do not apply these numbers elsewhere.

AI assistance was used during the reverse-engineering analysis; all parameters and steps were verified by the author on real hardware (see [docs/evidence.md](docs/evidence.md)).

## Risks & Disclaimer

- **No affiliation**: This is an independent technical write-up with no affiliation with or authorization from Sony Corporation. Names and trademarks such as Sony and ZV-1 belong to their respective owners.
- **Ownership & radio regulations**: Use this only on equipment you lawfully own. This camera is factory-certified for 2.4 GHz operation only; transmitting on 5 GHz may be subject to local radio regulations (e.g., SRRC in China, FCC in the US, Giteki in Japan). Check your local rules before enabling it.
- **Bricking & warranty**: Modifying system files and internal attributes can void your warranty, cause data loss, or brick the camera. The community-discussed BootROM / fastboot recovery path is **unverified** on the ZV-1 (see [docs/evidence.md](docs/evidence.md)), so having a backup does not guarantee you can recover from a bad write. You proceed entirely at your own risk, and the author accepts no liability for any damage or loss.
- **No proprietary files**: This repository does not host or distribute any Sony firmware or system files. Hashes are provided strictly for verification; obtain all required files from your own device or official channels.

## How It Works

Out of the factory, 5 GHz is hidden by three stacked layers. Unlocking it means adjusting all three in order:

1. **Menu variant without the Band item**: The Wi-Fi Settings page has multiple menu layouts selected by a jump table in `/usr/lib/CautionConfig.so` via a "selector byte." The China-market ZV-1 ships pointing to a 4-item variant (no Band). Patching 1 byte in that jump-table entry switches it to the 5-item variant that includes "Band."
2. **Three internal attributes**: In the camera's settings database (Backup attributes), 1 attribute is the Band menu master switch (off by default), and 2 attributes select the Wi-Fi calibration profiles (pointing to a 2.4 GHz-only profile by default, which must be switched to dual-band profiles).
3. **Warm-boot snapshot**: The `nflasha5` partition holds a WBI warm-boot snapshot that restores the old menu state on boot. If the menu still does not change after a cold boot, zeroing the snapshot header invalidates it and forces the camera to drop the stale snapshot and boot cleanly from the updated settings via a full Linux cold boot (normal power cycles **do not** automatically rebuild the WBI snapshot; see Known Side Effects & Critical Warnings below). This step is conditional and has no soft rollback, so it is handled separately below.

## Prerequisites

- **Physical Windows PC**: Do not use a virtual machine (the camera disconnects and re-enumerates when entering service mode, and VMs drop it easily). Requires administrator privileges and ≥ 5 GiB of free space for backups.
- **Connection tools**: ma1co's [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) (`pmca-console serviceshell` to enter a service session) and Zadig to bind the libusb driver to the re-enumerated USB device.
- **Camera prep**: Fully charged battery or AC adapter—do not lose power at any point. Set "Power Save Start Time / Auto Power Off" to the longest value or off, and set USB Connection to "Auto."
- **SD card**: Backups are written to the card first and then copied to a private folder on your PC (they contain device-specific data; do not publish them).

### Full-Device Backup (Required Before Writing)

Do not run any write step until your backup passes verification. A backup preserves the original `CautionConfig.so` (letting you soft-roll back the 1-byte patch) and keeps raw partition images in case a ZV-1 recovery path is verified in the future; again, because recovery is currently unverified, a backup is not a one-click safety net.

In the service session, read each of the following **twice**, computing SHA-256 on each pass and comparing both passes byte for byte:

- `/dev/nflasha` (full user-area disk)
- `/dev/nflashaB0`, `/dev/nflashaB1` (both boot partitions)
- `/dev/nflasha5` (60 MiB, WBI warm-boot snapshot partition; required for pre-write comparison in the WBI step, and both passes must be byte-identical)
- Copy `/usr/lib/CautionConfig.so` separately for safekeeping (referred to below as `<original copy>`)

**Pass criteria**: Both boot partitions must match byte-for-byte across passes and must not be all `0x00` or all `0xFF` (which indicates a broken read path). The full user-area disk may show minor differences between passes on a live system, but only in settings/log partitions—if a system partition such as `/usr` differs between passes, stop and check the connection. See [docs/evidence.md](docs/evidence.md) for a sample backup hash list.

## Pre-Write Checklist

Read each value from your camera in the service session and check it against the table below. **If any single item does not match, stop**—your unit is not in the same state verified here, so do not apply these parameters.

| Check item | Expected value |
|---|---|
| `/usr/lib/CautionConfig.so` size | 16,453,532 bytes |
| `/usr/lib/CautionConfig.so` SHA-256 | `5b0152c3c936a26b2638023916bc739e2ec54804240296fe8f16af36d22cd11a` |
| Current value at file offset `0xcafB00` | `0x15` |
| Attribute `0x01070316` (menu selector byte) | `0x54` |
| Attribute `0x01071C54` (band menu master switch), original value | `00` |
| Attribute `0x00A5000B` (AP calibration profile selection), original value | `09` |
| Attribute `0x00A5000C` (STA calibration profile selection), original value | `09` |
| `/usr` mount state and free space | see below |

Note: These are factory readings for the **China-market unit**. Other regions have different defaults (for example, US/Canada units do not use `09` for the calibration profiles). Stop immediately on any mismatch.

**Choosing a write method**: Check `/usr`'s mount state and free space first. On the tested unit, `/usr` was mounted read-only with ~9.8 MiB free—too small for a second 16 MB copy—so an in-place 1-byte write was used. If `/usr` on your unit is writable with plenty of free space, you can instead write a temporary file in the same directory, verify its hash and 1-byte diff, and atomically `rename()` it into place. **Either way, never overwrite the original file in a way that truncates it.**

## Write Steps

Run the following commands in the service-session shell **one at a time and check each output**. Do not continue if a check fails.

First, create a 1-byte file `/tmp/b0b` containing `0x0b` and verify both checks before using it:

```
busybox printf '\013' > /tmp/b0b
busybox wc -c /tmp/b0b
busybox od -tx1 /tmp/b0b
```

Criteria: `wc -c` prints **1**, and `od -tx1` shows byte **0b**. **Do not use `echo`**—it can add a newline or handle escapes differently, resulting in the wrong length.

### Step 1: Dry Run on the SD-Card Copy

Test the patch on a copy first to confirm the command and checks before touching the live file. `/mnt/zv1bak/` below is the example SD-card backup path from the test unit; substitute your own path:

```
busybox cp <original copy> /mnt/zv1bak/test.so
busybox dd if=/tmp/b0b bs=1 seek=13302528 count=1 1<>/mnt/zv1bak/test.so
busybox wc -c /mnt/zv1bak/test.so
busybox cmp -l <original copy> /mnt/zv1bak/test.so
```

Notes: This camera's BusyBox `dd` is built without `conv=notrunc`, so POSIX read/write redirection `1<>` is used to avoid truncating the file. `seek=13302528` is offset `0xcafB00`.

Dry-run pass criteria (both required):

- File size is still **16453532** bytes;
- `cmp -l` outputs **exactly one line**: `13302529  25  13` (1-based byte offset; octal values where `25` = `0x15` and `13` = `0x0b`).

### Step 2: In-Place Write on the Live File

Record the original file permissions first so you can restore them at the end (**restore permissions before remounting `/usr` read-only**, as permissions cannot be changed once read-only):

```
busybox ls -l /usr/lib/CautionConfig.so
```

Note: The tested unit reported `555`, whereas the official firmware archive lists `660`. Do not copy either value blindly—restore whatever `ls -l` reports on your own camera.

Also note that during a service session, `CautionConfig.so` is mapped `r-xp` by the camera's main process. Patching 1 byte inside a data table touches no code and caused no issues in testing, but **do not press any camera buttons or touch the screen during this step**, and **only use this in-place 1-byte write**—do not replace the entire file while it is mapped.

Once the dry run passes, remount `/usr` writable and apply the patch:

```
mount -o remount,rw /usr
busybox dd if=/tmp/b0b bs=1 seek=13302528 count=1 1<>/usr/lib/CautionConfig.so
busybox fsync /usr/lib/CautionConfig.so
sync
```

Verify immediately (while `/usr` is still writable):

```
busybox wc -c /usr/lib/CautionConfig.so
busybox cmp -l <original copy> /usr/lib/CautionConfig.so
busybox sha256sum /usr/lib/CautionConfig.so
```

Pass criteria: size is still `16453532`; `cmp -l` still outputs only `13302529  25  13`; whole-file SHA-256 is **`34ff075845b6b897ed6b0af7e310d209ea7d4eb8ac9afbcedcddabd45823367f`**.

After all checks pass, restore permissions and remount `/usr` read-only in that exact order (replace `XXX` with the permissions you recorded):

```
busybox chmod XXX /usr/lib/CautionConfig.so
mount -o remount,ro /usr
```

### Step 3: Write the Three Attributes (Profiles First, Master Switch Last)

Write each attribute using the camera's built-in `bk.elf` (`writeBackup` → `saveBackup` → read-back; `bk.elf` is already on the camera, no third-party download needed). Keep the order: update both calibration profiles before enabling the master switch so that stopping midway leaves the camera in a consistent old state.

| Order | Attribute | Original | Target | Meaning |
|---|---|---|---|---|
| 1 | `0x00A5000B` | `09` | `02` | AP (camera hotspot) path switches to dual-band calibration profile #02 |
| 2 | `0x00A5000C` | `09` | `16` (i.e. 0x16) | STA (router connection) path switches to dual-band calibration profile #22 |
| 3 | `0x01071C54` | `00` | `01` | Band menu master switch turned on |

For each item: write → save (`saveBackup` succeeds) → read back, and proceed only when the read-back matches the target. After all three are done, read back the selector byte `0x01070316` once more to confirm it is still `54`.

### Step 4: Cold-Boot Verification

Exit the service session, power off normally, **remove the battery for at least 10 seconds**, then reinsert it and power on. Open "Network → Wi-Fi Settings" and check for the "Band" item:

- **Present**: Unlock is complete; skip the WBI section below.
- **Still the old menu**: Do not repeat the file patch or attribute writes (your read-backs already confirmed them); proceed to WBI invalidation below.

## WBI Invalidation (Conditional, No Soft Rollback)

Run this **only if** the menu still has not changed after Step 4's cold boot. Zeroing the first 512 bytes of `nflasha5` invalidates the warm-boot snapshot so the camera boots from the new files and settings instead of restoring the stale snapshot (note: normal power cycles **do not** automatically rebuild this snapshot, which noticeably affects cold-boot speed; see Known Side Effects & Critical Warnings below).

Prerequisites (both required):

- `nflasha5` has been backed up separately **twice** with byte-identical passes (total length **62,914,560 bytes**, 60 MiB);
- Compare the SHA-256 of the first 512 bytes of `/dev/nflasha5` against your backup file to make sure you are targeting the right partition. Both hashes must match character for character—stop if they do not:

```
busybox dd if=/dev/nflasha5 bs=512 count=1 | busybox sha256sum
busybox dd if=<a5 backup file> bs=512 count=1 | busybox sha256sum
```

Zero the first 512 bytes (run one at a time, watching the output):

```
busybox dd if=/dev/zero bs=512 count=1 1<>/dev/nflasha5
sync
```

Verify after writing (one at a time):

```
busybox hexdump -C -n 32 /dev/nflasha5
busybox dd if=/dev/nflasha5 bs=512 skip=1 | busybox sha256sum
busybox dd if=<a5 backup file> bs=512 skip=1 | busybox sha256sum
```

(If `hexdump` is unavailable, replace the first command with `busybox xxd -l 32 /dev/nflasha5`.)

Post-write criteria (both required):

- The first 32 bytes are all `0x00`;
- The two trailing hashes match **character for character**, and both `dd` runs report **`122879+0 records`** (the remaining 62,914,048 bytes after skipping 512 bytes; an incorrect record count means the read was incomplete and the hash cannot be trusted), confirming nothing past the header was touched.

> **Warning 1: Do not add `status=none` to `dd` in verification commands.** The camera's stripped-down `dd` may not support it; if it errors out, both pipes feed empty input to `sha256sum` and return two matching empty hashes—a false pass.
>
> **Warning 2: Watch `skip` vs. `seek`.** `skip` skips on read; `seek` positions on write. One letter apart, very different consequences. The verification commands above use `skip=1`; before pressing Enter on any write command, double-check the positioning arguments character by character so you do not write into the middle of a partition.

Once the checks pass, power off, remove the battery completely, reinstall it, and power on (this boot—and future cold boots after full RAM power loss—will be noticeably slower at ~3–5 s as a normal full Linux cold boot; do not cut power), then check Wi-Fi Settings for the "Band" item.

This step has **no soft rollback**: once zeroed, the old snapshot cannot be directly restored except via the unverified fastboot path, so the double backup and pre-write comparison are essential.

## Rollback Notes

- **Three attributes**: Write back the original values in reverse order—set `0x01071C54` back to `00` first, then restore `0x00A5000B` and `0x00A5000C` to `09`. Save and read back after each write.
- **System file**: Restore from `<original copy>` using the same in-place 1-byte write from Step 2 (writing `0x15` back over `0x0b`) or temporary-file + atomic `rename()`, then verify with `cmp` and SHA-256 (returning to the original `5b0152c3…` hash).
- **WBI snapshot**: Restoring it is unverified; do not treat having an `nflasha5` backup as a guaranteed restore path, and **never** flash a pre-unlock `a5.p1.img` backup back to `/dev/nflasha5` (see Critical Warnings below).

## Results

![The "Band" item appears in the Wi-Fi Settings menu after the unlock, currently set to 5GHz](docs/images/wifi-band-5ghz.jpg)

*Photo of the real unit: after the unlock, the Wi-Fi Settings menu gains a "Band" item, currently set to 5GHz.*

This was tested on 2026-12-05 on a China-market Sony ZV-1 running firmware 2.01. After cold-booting, the Wi-Fi Settings menu grew from 4 items to 5, adding "Band" with 5 GHz selectable (full read-back logs in [docs/evidence.md](docs/evidence.md)). With Band set to 5 GHz, "Send to Smartphone" worked as expected: the camera created a 5 GHz hotspot, a phone connected, and photo transfer completed.

Untested scope & caveats: Joining a home 5 GHz router as a STA client was not tested. Because the hardware was only certified for 2.4 GHz, 5 GHz range and throughput may not match a natively dual-band body. Also note that **an official firmware update will overwrite these changes**.

## Known Side Effects & Critical Warnings

- **Known side effect (slower cold boot after ~1 day or battery pull)**: After clearing the `/dev/nflasha5` WBI header, short power-offs (minutes to a few hours, relying on LPDDR self-refresh) still resume almost instantly. However, **the first cold boot after ~1 day (once RAM loses power) or after removing the battery slows down from the stock ~0.5–1 s to ~3–5 s** (falling back to a full Linux cold boot), and normal power cycles **do not** automatically rebuild the WBI snapshot. This causes no harm to the hardware or flash memory itself, but noticeably impacts quick-snap responsiveness—weigh this trade-off before proceeding.
- **Cannot be bypassed by "reflashing stock then reapplying the unlock"**: Although an official firmware update package restores the stock `WBI1` snapshot, reapplying `/usr` patches afterward still requires clearing the old snapshot; otherwise the stale snapshot overwrites the updated menu or conflicts with newly added `.so` libraries.
- **Critical warnings**:
  - **Never flash a pre-unlock `a5.p1.img` backup back to `/dev/nflasha5`**: doing so breaks the unlock, and if additional `/usr/lib/*.so` libraries have been added (e.g., donor libraries for FTP), ext2 inode mismatches can trigger crashes or a boot loop;
  - **Never bypass `im.elf` by running `echo warm > /sys/power/state` directly in `serviceshell`**: high risk of deadlock, black screen, or bricking the camera;
  - **Do not blindly attempt factory BIS self-baking (writing an `"invl"` header) on real hardware**: ZV-1 has no verified hardware unbrick fallback for this yet—do not try it without thorough prior verification.
- **Daily mitigation tips**: When not transferring photos, turn off the FTP transfer function and Bluetooth power-off connection in the camera menu to extend the LPDDR self-refresh retention window and reduce Wi-Fi scan delay on cold boot.

## Related Projects

Other verified unlocks coexisting on the same Sony ZV-1 (China-market, firmware 2.01):

- [zv1-minss-ftp-unlock-notes](https://github.com/Shangjin-Xiao/zv1-minss-ftp-unlock-notes) — ISO AUTO Minimum Shutter Speed (Min SS) & FTP transfer unlock notes
- [zv1-superior-auto-unlock-notes](https://github.com/Shangjin-Xiao/zv1-superior-auto-unlock-notes) — Superior Auto coexistence unlock notes

## Acknowledgements

The unlock method is based on dino2048's [ZV-E10 5 GHz unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock); the connection tool is ma1co's Sony-PMCA-RE.

The research analysis and documentation for these notes were prepared with AI assistance; all on-device operations and verification were performed by the author.

In the same period, MaxDYF also published a similar solution ([ZV1-Custom](https://github.com/MaxDYF/ZV1-Custom)), and both sides arrived at the same core parameters; this document is the author's independently completed real-hardware reproduction record and can be cross-referenced with it.

## License

This document is released under CC BY 4.0. See `LICENSE` in the repository root for details.
