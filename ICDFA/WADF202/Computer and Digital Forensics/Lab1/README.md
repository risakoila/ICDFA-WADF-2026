# Digital Forensics Practical Lab 1: Ch01InChap01.dd

Forensic examination of a training disk image using **Autopsy 4.23.1** and **The Sleuth Kit** (WADF202 Computer and Digital Forensics, ICDFA). Case ICDFA_Ch01_lab, case number ICDFA-01.

## Overview

The lab simulates a junior analyst task: identify deleted files, recover office documents, run keyword searches, preserve every step, verify evidence integrity and write a repeatable report. The original image is never modified.

| Item | Detail |
|---|---|
| Evidence | `Ch01InChap01.dd`, 1,474,560 bytes, raw FAT12 volume |
| MD5 | `a117773bcf1fc88ec0ab8e0a349fbbcb` |
| SHA-256 | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |
| Part A | Autopsy 4.23.1 (Windows) |
| Part B | Sleuth Kit command line (Kali Linux VM) |

The image itself is **not** included in this repository.

## Key findings

- Four deleted files: `Billing Letter.doc`, `confirmation.txt`, `letter1.txt`, `Regrets.doc`.
- `INCOME.XLS` is **allocated**, not deleted: metadata address 13, 13,824 bytes, sectors 285 to 311.
- `icat` and `tsk_recover` produce byte-identical copies (MD5 `6a2e65afc5af4fc5f9da2859df134eac`).
- The image hash was unchanged at the end of the work, on both Kali and Windows.
- Autopsy exported `Income.xls` and `Billing Letter.doc` under swapped names; the files are identified by hash and size in the report.

## Repository layout

```
docs/        ICDFA_Ch01_Forensic_Report.pdf   full forensic report with embedded screenshots (47 figures)
recovered/   recovered files (icat, tsk_recover, Autopsy export)
reports/     command outputs, hash lists, Autopsy report
logs/        terminal and PowerShell session logs
```

The screenshots are embedded in the report as numbered figures (for example Figure 35 is the `istat` output).

## Reproduce the Sleuth Kit steps

```bash
IMG=evidence/Ch01InChap01.dd
md5sum $IMG ; sha256sum $IMG            # hash first, before any analysis
chmod a-w $IMG                          # protect the original

img_stat $IMG
mmls $IMG
fsstat $IMG
fls -r $IMG                             # recursive listing
fls -rd $IMG                            # deleted entries only
fls -r $IMG | grep -i income            # find the metadata address (13)
istat $IMG 13                           # size, times, data units
icat $IMG 13 > recovered/icat/INCOME_icat.XLS
blkcat $IMG 285 27 > recovered/blkcat/INCOME_blkcat_raw.bin   # 27 sectors x 512 = 13,824 bytes, no slack
tsk_recover -e $IMG recovered/tsk_recover/all
md5sum recovered/icat/* recovered/blkcat/* recovered/tsk_recover/all/Income.xls
```

## Reproduce the Autopsy steps

1. New single-user case, then add `Ch01InChap01.dd` as a Disk Image (time zone Africa/Nairobi, orphan files not ignored).
2. Run the ingest modules, including Hash Lookup and Keyword Search.
3. Review Views > Deleted Files, extract the relevant files and note their hashes.
4. Search `income`, `xls` and a term from the documents; tag the relevant files.
5. Generate an HTML report.

## Status

Outstanding items are listed in section 9 of the report: the `blkcat` run, copying the Autopsy HTML report folder into `reports/`, and a LibreOffice conversion of the recovered spreadsheet.

## Requirements

- Kali Linux (or any Linux with `sleuthkit` installed)
- Autopsy 4.23.1
- LibreOffice (to open the recovered spreadsheet)

## Author

RISA THOMAS KOILA, C11/26/FCDF/17156

This work was completed for training purposes only.
