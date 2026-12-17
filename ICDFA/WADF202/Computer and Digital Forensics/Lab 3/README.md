# Lab 3: Data Carving with XXD, The Sleuth Kit, Binwalk and Scalpel

Digital forensics lab report and supporting screenshots. The lab examines raw file content, identifies file signatures, looks for embedded content and carves deleted files from a USB forensic image, using only the authorised training files.

## Contents of this repository

```
.
├── README.md
├── Lab3_Data_Carving_Report.pdf     # final report
├── Lab3_Data_Carving_Report.docx    # editable version
└── screenshots/                     # 76 screenshots named by lab part and figure number
```

The evidence files themselves are not stored here (they are large training files). Download them from the sources below.

## Why data carving

When directory entries or inodes are deleted or damaged, the file system can no longer point to a file's data. Carving ignores the file system and searches raw bytes for known headers and footers (for JPEG: `FF D8` and `FF D9`). It can recover content, but not file names or timestamps.

## Evidence

| Name | Size (bytes) | MD5 | SHA-256 |
|---|---|---|---|
| Ch01InChap01.dd | 1,474,560 | `a117773bcf1fc88ec0ab8e0a349fbbcb` | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |
| J_ub_law.jpg | 1,692,150 | `83a360ac7f7e0ca318e5bfe39f95f137` | `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` |
| 120M.7z | 36,720,470 | `dfe7b5424e54cd1bf50d5df47aceeb3c` | `2d2a3d93c9ec65bcad9f89c9894429ea72caa8add07726a3b96ec9a6ab6a58ce` |
| usb_fat_carving.001 (extracted) | 124,780,544 | `ba4a1d0ba49f4a6667b00a3b3e85e604` | `9bfe4b5634ade30764f0e581a4686930f7fab0472378595b789b0cdb248c91d9` |

Sources:
- `J_ub_law.jpg`: https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/file_carving/usb_file/J_ub_law.jpg
- `120M.7z`: https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/file_carving/usb_image/120M.7z
- `Ch01InChap01.dd`: link given in the Module 7 slides (dropbox.com/s/nw23q14vzsykyup/Ch01InChap01.dd)

## Environment

- Kali Linux (virtual machine), zsh
- The Sleuth Kit (`img_stat`, `mmls`, `fsstat`, `fls`, `istat`, `icat`, `blkcat`), `xxd`, `strings`, `binwalk`
- Scalpel 1.60, 7-Zip 26.00, ImageMagick (`display`)

## Working layout

```bash
mkdir -p ~/lab3/{evidence,output,carved}
cd ~/lab3/evidence
md5sum * > ../output/original_hashes.txt
sha256sum * >> ../output/original_hashes.txt
chmod a-w *        # protect the originals
```

## Reproducing each part

**Part A: signatures and hex**
```bash
xxd J_ub_law.jpg | head -5
xxd J_ub_law.jpg | tail -3
xxd -p J_ub_law.jpg > ../output/J_ub_hexdump.txt
tr -d '\n' < ../output/J_ub_hexdump.txt > ../output/J_ub_law_oneline.txt
grep -o 'ffd8ffe1' ../output/J_ub_law_oneline.txt | head -1
grep -o 'ffd9' ../output/J_ub_law_oneline.txt | tail -1
xxd -r -p ../output/J_ub_hexdump.txt ../output/J_ub_law_reverse.jpg
md5sum J_ub_law.jpg ../output/J_ub_law_reverse.jpg
sha256sum J_ub_law.jpg ../output/J_ub_law_reverse.jpg
```

**Part B: metadata-like strings**
```bash
strings -n 6 J_ub_law.jpg | less
strings J_ub_law.jpg | grep -iE "exif|canon|nikon|apple|samsung|software|photoshop|date|20[0-9]{2}|name|author|copyright"
xxd -s 0x100 -l 0x9f J_ub_law.jpg
```

**Part C: The Sleuth Kit on Ch01InChap01.dd**
```bash
img_stat Ch01InChap01.dd
mmls Ch01InChap01.dd
fsstat Ch01InChap01.dd
fls -r Ch01InChap01.dd
fls -rd Ch01InChap01.dd
istat Ch01InChap01.dd 8
istat Ch01InChap01.dd 13
icat Ch01InChap01.dd 13 > ../output/inode13_Income.xls
icat -r Ch01InChap01.dd 8 > ../output/inode8_Billing_Letter.doc
blkcat Ch01InChap01.dd 285 | xxd | head
```
Use real inode and sector numbers from your own output. Typing `<inode>` literally makes zsh fail with a parse error.

**Part D: Binwalk**
```bash
binwalk J_ub_law.jpg
binwalk Ch01InChap01.dd
binwalk -e J_ub_law.jpg
```

**Part E: prepare the USB image**
```bash
mkdir -p ../output/usb
7z e 120M.7z -o../output/usb
IMG=~/lab3/output/usb/usb_fat_carving.001
img_stat $IMG
mmls $IMG                  # confirm the FAT16 start sector (128)
fsstat -o 128 $IMG
fls -r  -o 128 $IMG
fls -rd -o 128 $IMG
```

**Part F: Scalpel**
```bash
sudo cp /etc/scalpel/scalpel.conf ~/lab3/output/scalpel.conf.orig
sudo nano /etc/scalpel/scalpel.conf      # uncomment the jpg lines
scalpel -c /etc/scalpel/scalpel.conf -o ~/lab3/carved/scalpel_out $IMG
cat ~/lab3/carved/scalpel_out/audit.txt
file ~/lab3/carved/scalpel_out/jpg-*/*
md5sum ~/lab3/carved/scalpel_out/jpg-*/*
sha256sum ~/lab3/carved/scalpel_out/jpg-*/*
```
The Scalpel output folder must not already exist.

## Key results

- `J_ub_law.jpg` starts `FF D8 FF E1` (SOI + EXIF) and ends `FF D9` (EOI). A rebuild from the plain hexdump has identical MD5 and SHA-256 hashes.
- JPEG strings include NIKON CORPORATION / NIKON D4, Adobe Photoshop 21.1 (Macintosh), the name HOWARD KORN and dates from 2013 and 2020. Metadata can be edited, so it does not prove authorship.
- `Ch01InChap01.dd` is FAT12 with no partition table. Deleted files: inodes 8, 11, 15, 17. Inode 13 (Income.xls, sectors 285-311) and deleted inode 8 (Billing Letter.doc, sectors 237-283) were recovered with `icat`.
- `binwalk` found no embedded files in `J_ub_law.jpg`; `binwalk -e` could not extract anything (no utility found).
- The USB image has a FAT16 partition starting at sector 128 (confirmed with `mmls`).
- Scalpel 1.60 carved 17 JPEGs (`jpg-0-0` and `jpg-1-0`). `00000000.jpg` and `00000001.jpg` opened successfully.

## Limitations

- Proof of Module 7 review (dated slide screenshot) must be added by the analyst.
- `File_carving.docx` was not supplied separately; Part D used the other evidence.
- The date-edit demo in Part B was prepared but the edit was not captured.
- The edited Scalpel config lines are shown only indirectly, through the run output.
- The USB image was not re-hashed after carving.
- Carved files have numeric names and no timestamps; some carved ranges overlap and fragmentation is possible. Only two of 17 JPEGs were opened.
- Tool versions were captured only for Scalpel, 7-Zip and nano.

## Screenshot index

Each file in `screenshots/` is named `<figure>_<description>.png`; figure numbers match the report.

### Setup and evidence preservation

| Figure | Description | File |
|---|---|---|
| S1 | Working directory created: ~/lab3/{evidence,output,carved} | [S1_create_working_directories.png](screenshots/S1_create_working_directories.png) |
| S2 | Downloaded evidence files with sizes (ls -la) | [S2_evidence_listing_sizes.png](screenshots/S2_evidence_listing_sizes.png) |
| S3 | Hash commands run on the evidence folder (md5sum, sha256sum to original_hashes.txt) | [S3_hash_commands_first_run.png](screenshots/S3_hash_commands_first_run.png) |
| S4 | Evidence listing, original_hashes.txt contents (MD5 and SHA-256), then chmod a-w to protect the originals | [S4_evidence_hashes_and_readonly.png](screenshots/S4_evidence_hashes_and_readonly.png) |

### Part A: File signatures and hex analysis

| Figure | Description | File |
|---|---|---|
| A1 | JPEG header (FF D8 FF E1) and footer (FF D9): xxd / head -5 and xxd / tail -3 | [A1_xxd_header_and_footer.png](screenshots/A1_xxd_header_and_footer.png) |
| A2 | First 120 bytes of J_ub_law.jpg: xxd -l 120 | [A2_xxd_first_120_bytes.png](screenshots/A2_xxd_first_120_bytes.png) |
| A3 | Hex from a start address: xxd -s 0x100 -l 0x40 (Adobe Photoshop 21.1 string visible) | [A3_xxd_from_address_0x100.png](screenshots/A3_xxd_from_address_0x100.png) |
| A4 | Plain hexdump created (xxd -p) and reversed (xxd -r -p) into J_ub_law_rebuilt.jpg | [A4_plain_hexdump_and_rebuild.png](screenshots/A4_plain_hexdump_and_rebuild.png) |
| A5 | MD5 and SHA-256 of original vs rebuilt JPEG: identical | [A5_hash_comparison_rebuilt.png](screenshots/A5_hash_comparison_rebuilt.png) |
| A6 | Newlines removed with tr, header ffd8ffe1 and tail ffd9 found by grep; second reverse (J_ub_law_reverse.jpg) with matching hashes | [A6_plain_hexdump_search_and_reverse.png](screenshots/A6_plain_hexdump_search_and_reverse.png) |
| A7 | ImageMagick installed to display images | [A7_install_imagemagick.png](screenshots/A7_install_imagemagick.png) |
| A8 | display command run on the reconstructed image | [A8_display_command_reverse.png](screenshots/A8_display_command_reverse.png) |
| A9 | Reconstructed J_ub_law_reverse.jpg opened in ImageMagick | [A9_reconstructed_image_opened.png](screenshots/A9_reconstructed_image_opened.png) |

### Part B: Metadata-like content

| Figure | Description | File |
|---|---|---|
| B1 | strings -n 6 J_ub_law.jpg / less | [B1_strings_n6_less_command.png](screenshots/B1_strings_n6_less_command.png) |
| B2 | strings output: NIKON CORPORATION, NIKON D4, Adobe Photoshop 21.1 (Macintosh), dates, HOWARD KORN, lens, serial number | [B2_strings_camera_software_name_dates.png](screenshots/B2_strings_camera_software_name_dates.png) |
| B3 | strings output: ICC profile and Adobe copyright string | [B3_strings_icc_profile_copyright.png](screenshots/B3_strings_icc_profile_copyright.png) |
| B4 | strings output: remaining binary noise to (END) | [B4_strings_end_of_output.png](screenshots/B4_strings_end_of_output.png) |
| B5 | strings filtered with grep -iE (exif, nikon, software, photoshop, date, name, copyright) | [B5_strings_grep_metadata_terms.png](screenshots/B5_strings_grep_metadata_terms.png) |
| B6 | XMP edit history lines (Adobe Photoshop 21.1 saves with 2020 dates) | [B6_strings_xmp_history.png](screenshots/B6_strings_xmp_history.png) |
| B7 | End of XMP block and the copyright line | [B7_strings_xmp_end_copyright.png](screenshots/B7_strings_xmp_end_copyright.png) |
| B8 | xxd J_ub_law.jpg / head -30 (EXIF header bytes) | [B8_xxd_head_30.png](screenshots/B8_xxd_head_30.png) |
| B9 | Photoshop block at 0x100, 0x9f bytes: software, date and name HOWARD KORN | [B9_photoshop_block_0x100_name.png](screenshots/B9_photoshop_block_0x100_name.png) |
| B10 | Working copy created (J_ub_law_tamper.jpg) and the date 2020:08:20 located at decimal offset 300 | [B10_date_offset_tamper_copy.png](screenshots/B10_date_offset_tamper_copy.png) |
| B11 | Remaining output of strings -t d / grep 2020 | [B11_date_search_remaining_output.png](screenshots/B11_date_search_remaining_output.png) |

### Part C: Data units with The Sleuth Kit

| Figure | Description | File |
|---|---|---|
| C1 | img_stat Ch01InChap01.dd (raw image, 512-byte sectors) | [C1_img_stat_ch01.png](screenshots/C1_img_stat_ch01.png) |
| C2 | mmls (no partition table output) and fsstat: FAT12 | [C2_mmls_empty_and_fsstat.png](screenshots/C2_mmls_empty_and_fsstat.png) |
| C3 | fsstat continued: metadata range and FAT contents (sectors 33-236 and 285-311) | [C3_fsstat_fat_contents.png](screenshots/C3_fsstat_fat_contents.png) |
| C4 | fls -r: files with inode numbers (deleted entries marked *) | [C4_fls_r_inodes.png](screenshots/C4_fls_r_inodes.png) |
| C5 | fls -rd: deleted entries only (inodes 8, 11, 15, 17) | [C5_fls_rd_deleted_only.png](screenshots/C5_fls_rd_deleted_only.png) |
| C6 | istat on deleted inode 8: Not Allocated, sectors 237-283 | [C6_istat_inode8_deleted.png](screenshots/C6_istat_inode8_deleted.png) |
| C7 | istat inode 8 (repeat capture) | [C7_istat_inode8_repeat.png](screenshots/C7_istat_inode8_repeat.png) |
| C8 | istat on allocated inode 13: sectors 285-311 | [C8_istat_inode13_allocated.png](screenshots/C8_istat_inode13_allocated.png) |
| C9 | icat inode 13 saved to recovered_by_13.bin | [C9_icat_inode13.png](screenshots/C9_icat_inode13.png) |
| C10 | icat inode 13 (Income.xls) and icat -r inode 8 (Billing_Letter.doc) | [C10_icat_inode13_and_inode8.png](screenshots/C10_icat_inode13_and_inode8.png) |
| C11 | file command on recovered files: Composite Document File V2 (Excel and Word) | [C11_file_type_of_recovered.png](screenshots/C11_file_type_of_recovered.png) |
| C12 | blkcat on sector 285 piped to xxd: OLE signature D0CF11E0 | [C12_blkcat_sector285.png](screenshots/C12_blkcat_sector285.png) |
| C13 | blkcat using the sector variable (repeat) | [C13_blkcat_variable_sector.png](screenshots/C13_blkcat_variable_sector.png) |
| C14 | Ext4 comparison: tune2fs shows 4096-byte blocks on /dev/sda1 | [C14_ext4_block_size_tune2fs.png](screenshots/C14_ext4_block_size_tune2fs.png) |

### Part D: Embedded files with Binwalk

| Figure | Description | File |
|---|---|---|
| D1 | binwalk J_ub_law.jpg: JPEG/EXIF at 0, TIFF at 12, copyright string at 26844 | [D1_binwalk_jpg.png](screenshots/D1_binwalk_jpg.png) |
| D2 | binwalk J_ub_law.jpg (repeat capture) | [D2_binwalk_jpg_repeat.png](screenshots/D2_binwalk_jpg_repeat.png) |
| D3 | binwalk Ch01InChap01.dd: no signatures reported | [D3_binwalk_ch01_dd.png](screenshots/D3_binwalk_ch01_dd.png) |
| D4 | binwalk Ch01InChap01.dd (repeat capture) | [D4_binwalk_ch01_dd_repeat.png](screenshots/D4_binwalk_ch01_dd_repeat.png) |
| D5 | binwalk -e J_ub_law.jpg: extraction warning, nothing extracted | [D5_binwalk_e_jpg_warning.png](screenshots/D5_binwalk_e_jpg_warning.png) |
| D6 | binwalk -e run from output/: no .extracted folder created | [D6_binwalk_e_from_output_folder.png](screenshots/D6_binwalk_e_from_output_folder.png) |
| D7 | Error: dd with <offset> and <len> placeholders rejected by zsh (parse error) | [D7_dd_placeholder_error.png](screenshots/D7_dd_placeholder_error.png) |

### Part E: Prepare the USB image

| Figure | Description | File |
|---|---|---|
| E1 | Hashes of 120M.7z, and error from typing '7z 1' instead of '7z l' (Unsupported command) | [E1_zip_hashes_and_7z_typo_error.png](screenshots/E1_zip_hashes_and_7z_typo_error.png) |
| E2 | 7z e 120M.7z extracted into output/usb: Everything is Ok | [E2_extract_7z_to_output_usb.png](screenshots/E2_extract_7z_to_output_usb.png) |
| E3 | Extracted files: usb_fat_carving.001 (124780544 bytes) and usb_fat_carving.001.txt | [E3_extracted_usb_files.png](screenshots/E3_extracted_usb_files.png) |
| E4 | MD5 and SHA-256 of the extracted image and text file | [E4_extracted_image_hashes.png](screenshots/E4_extracted_image_hashes.png) |
| E5 | img_stat and mmls of the USB image: FAT16 partition starts at sector 128 | [E5_img_stat_mmls_usb.png](screenshots/E5_img_stat_mmls_usb.png) |
| E6 | fsstat -o 128: FAT16, volume label USB, data area 480-243583 | [E6_fsstat_offset_128.png](screenshots/E6_fsstat_offset_128.png) |
| E7 | fls -r -o 128 (part 1): allocated and deleted files | [E7_fls_r_usb_part1.png](screenshots/E7_fls_r_usb_part1.png) |
| E8 | fls -r -o 128 (part 2) with readme files and virtual entries | [E8_fls_r_usb_part2.png](screenshots/E8_fls_r_usb_part2.png) |
| E9 | fls -rd -o 128 (part 1): deleted files only | [E9_fls_rd_usb_part1.png](screenshots/E9_fls_rd_usb_part1.png) |
| E10 | fls -rd -o 128 (part 2): deleted files only | [E10_fls_rd_usb_part2.png](screenshots/E10_fls_rd_usb_part2.png) |

### Part F: Carve deleted files with Scalpel

| Figure | Description | File |
|---|---|---|
| F1 | Original scalpel.conf backed up to the output folder | [F1_backup_scalpel_conf.png](screenshots/F1_backup_scalpel_conf.png) |
| F2 | Config located in /etc/scalpel, opened in nano and a copy saved as scalpel.conf.edited | [F2_scalpel_conf_edit_and_copy.png](screenshots/F2_scalpel_conf_edit_and_copy.png) |
| F3 | scalpel -h (version 1.60), part 1 | [F3_scalpel_help_1.png](screenshots/F3_scalpel_help_1.png) |
| F4 | scalpel -h, part 2 | [F4_scalpel_help_2.png](screenshots/F4_scalpel_help_2.png) |
| F5 | Scalpel run: two jpg rules active (8 + 9 files), 17 files carved | [F5_scalpel_run_17_files.png](screenshots/F5_scalpel_run_17_files.png) |
| F6 | audit.txt: command line, output directory, configuration file | [F6_audit_txt_header.png](screenshots/F6_audit_txt_header.png) |
| F7 | audit.txt: list of carved files with start offset and length (part 1) | [F7_audit_txt_carved_list_1.png](screenshots/F7_audit_txt_carved_list_1.png) |
| F8 | audit.txt: carved file list (part 2) and completion time | [F8_audit_txt_carved_list_2.png](screenshots/F8_audit_txt_carved_list_2.png) |
| F9 | find of carved files: jpg-0-0 and jpg-1-0 folders and audit.txt | [F9_find_carved_files.png](screenshots/F9_find_carved_files.png) |
| F10 | file command on carved files, 00000000 to 00000005 | [F10_file_types_carved_1.png](screenshots/F10_file_types_carved_1.png) |
| F11 | file command on carved files, 00000006 to 00000010 | [F11_file_types_carved_2.png](screenshots/F11_file_types_carved_2.png) |
| F12 | file command on carved files, 00000011 to 00000016 | [F12_file_types_carved_3.png](screenshots/F12_file_types_carved_3.png) |
| F13 | MD5 of carved files (part 1) | [F13_md5_carved_1.png](screenshots/F13_md5_carved_1.png) |
| F14 | MD5 of carved files (part 2) | [F14_md5_carved_2.png](screenshots/F14_md5_carved_2.png) |
| F15 | SHA-256 of carved files (part 1) | [F15_sha256_carved_1.png](screenshots/F15_sha256_carved_1.png) |
| F16 | SHA-256 of carved files (part 2) | [F16_sha256_carved_2.png](screenshots/F16_sha256_carved_2.png) |
| F17 | display commands used to open the first two carved JPEGs | [F17_display_commands_two_jpegs.png](screenshots/F17_display_commands_two_jpegs.png) |
| F18 | Carved 00000000.jpg opened successfully | [F18_carved_jpeg_00000000_opened.png](screenshots/F18_carved_jpeg_00000000_opened.png) |
| F19 | Carved 00000001.jpg opened successfully | [F19_carved_jpeg_00000001_opened.png](screenshots/F19_carved_jpeg_00000001_opened.png) |
| F20 | ZIP archive lab3_evidence.zip created (part 1) | [F20_zip_evidence_part1.png](screenshots/F20_zip_evidence_part1.png) |
| F21 | ZIP archive contents (part 2) | [F21_zip_evidence_part2.png](screenshots/F21_zip_evidence_part2.png) |

## Notes

Only the authorised training files named in the lab guide were used. Original evidence was hashed before analysis and kept read-only.
