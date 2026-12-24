# Windows USB Storage Repair
**Author: VD | Windows 11 | December 24, 2026**

A free, beginner-friendly guide to restoring missing USB storage using built-in Windows tools.

## Actual repair results
A 128 GB SanDisk USB 3.2 Gen 1 displayed only a 5 MB FAT volume. Diagnostics showed two partitions, no write protection, healthy status, and 123,048,296,448 bytes (114.59 GiB) of controller-reported capacity. Rebuilding the partition layout restored the available storage.

| Property | Before | After |
|---|---|---|
| Visible storage | 5 MB | 114 GB (Windows display) |
| File system | FAT | exFAT |
| Drive letter | D: | E: |
| Partitions | 2 | 1 created |
| Cost | $0 | $0 |

## Causes
Bootable installers, Linux or encrypted partitions, interrupted formatting and damaged partition tables can make storage inaccessible. The exact origin of the original partitions was not established.

## Step-by-step repair and command breakdown
**WARNING: Back up files first. This removes existing partitions and normal access to their files. Selecting the wrong disk can erase Windows or another drive. Disconnect unnecessary external disks.**

Open Terminal as administrator. Enter each command separately, pressing Enter after each.

1. `diskpart` — opens Windows disk management.
2. `list disk` — lists physical disks.
3. `select disk 3` — selects the example USB. **Replace 3 with your verified USB disk number.**
4. `detail disk` — verify the selected device model and USB connection; check size against the disk list. Stop if uncertain.
5. `clean` — removes partition information. This is destructive.
6. `convert mbr` — initializes an MBR partition table. Use GPT instead for disks over 2 TiB.
7. `create partition primary` — creates a partition using available space.
8. `format fs=exfat quick label=SanDisk` — creates an exFAT filesystem. The quick option skips a full surface check; label names the volume.
9. `assign` — assigns an available drive letter.
10. `list volume` — verifies the new volume and capacity.
11. `exit` — closes DiskPart.

Open File Explorer > This PC to verify storage. Stop and investigate if any command fails.

## Complete command reference
Do not paste as an unattended script. Enter individually and stop after detail disk to verify the target.

```cmd
diskpart
list disk
select disk 3
detail disk
clean
convert mbr
create partition primary
format fs=exfat quick label=SanDisk
assign
list volume
exit
```

## Read-only diagnostics
Run in PowerShell, outside DiskPart. Replace 3 with the correct disk number.

```powershell
Get-Disk | Format-Table Number,FriendlyName,BusType,Size,PartitionStyle
Get-Disk -Number 3 | Format-List *
Get-Partition -DiskNumber 3
Get-Partition -DiskNumber 3 | Get-Volume
```

These commands list disks, inspect detailed properties, list partitions and display associated volumes respectively.

## Troubleshooting
| Problem | Solution |
|---|---|
| list is not recognized | Start DiskPart first |
| DiskPart displays help | Enter commands individually |
| Access denied | Open administrator terminal |
| No disk selected | Identify and select correct disk |
| Write protection | Investigate hardware or protection before continuing |
| No drive letter | Use assign after successful format |
| Incorrect capacity persists | Investigate controller and test flash |
| I/O error | Try another USB port and investigate hardware |

## Capacity and filesystem
Manufacturers use decimal GB; Windows commonly displays binary GiB labeled GB. A theoretical 128 GB equals 119.21 GiB. This drive reported 114.59 GiB, about 3.9% below advertised decimal capacity; the reason was not established. exFAT supports large files and modern Windows, macOS and Linux. FAT32 has a 4 GiB minus one byte file limit; NTFS is useful for Windows-focused storage.

## Limitations
Partition repair cannot fix physical flash failure, counterfeit capacity or controller faults. Healthy status does not establish physical integrity. A full write/read capacity test (e.g. H2testw) is recommended but was not performed here. Clean and quick format are not secure data erasure.

## Conclusion
The documented repair restored a 5 MB visible volume to 114 GB without additional software or replacement hardware. Personal identifiers and serial numbers are omitted.

## License
Documentation: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: VD.
