# USB Forensic Acquisition Lab (CIP-B102 Lab 4)

Forensic imaging of a test USB flash drive using `dd` on Kali Linux, with hash verification and read-only validation of the image.

## Objectives
- Prepare controlled USB evidence
- Acquire a whole-device raw image
- Verify integrity with MD5 and SHA-256
- Confirm the expected evidence file is in the image

## Environment
| Item | Detail |
|---|---|
| OS | Kali Linux (virtual machine) |
| Tool | dd (GNU coreutils) 9.7 |
| Source | USB flash drive, 15,938,355,200 bytes, FAT |
| Image format | Raw (`.dd`) |

## Procedure
Replace `/dev/sdX` with your USB device. **Check it carefully: using the wrong device can destroy data.**

```bash
# 1. Identify the USB
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINTS

# 2. Unmount and set read-only
sudo umount /dev/sdX1
sudo blockdev --setro /dev/sdX

# 3. Hash the source
sudo md5sum /dev/sdX | tee source_md5.txt
sudo sha256sum /dev/sdX | tee source_sha256.txt

# 4. Acquire the image
sudo dd if=/dev/sdX of=usb_image.dd bs=512 conv=noerror,sync status=progress

# 5. Hash the image
md5sum usb_image.dd | tee image_md5.txt
sha256sum usb_image.dd | tee image_sha256.txt

# 6. Validate read-only (use the loop device printed by losetup)
sudo losetup --find --show --read-only --partscan usb_image.dd
sudo mkdir -p /mnt/lab4
sudo mount -o ro /dev/loop0p1 /mnt/lab4
ls -lR /mnt/lab4/CIP-B102-Lab4-Evidence
sudo umount /mnt/lab4
sudo losetup -d /dev/loop0
```

## Results
31,129,600 records in and out; 15,938,355,200 bytes copied in about 34 minutes.

| Algorithm | Value (source and image) | Result |
|---|---|---|
| MD5 | `10829d290fbe8abcbebfbb94ee10556b` | Match |
| SHA-256 | `f1d93f787dece3fa069ffd32bc0c87ca10c8793161bebad71ca38b6ec30a5b07` | Match |

The evidence text file and sample image were both found in the acquired image.

## Limitations
- Software write protection was used, not a hardware write blocker.
- The source was not re-hashed after imaging.

## Lessons Learned
- Confirm the source device before running `dd`.
- Hashes provide an objective integrity check.
- Whole-device imaging and hashing take time, including for empty space.

## Note
The disk image and personal details are intentionally not included in this repository. For educational use on devices you own or are authorised to examine.
