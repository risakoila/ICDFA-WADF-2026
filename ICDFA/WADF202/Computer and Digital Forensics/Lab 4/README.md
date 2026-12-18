# Lab 4 - Steganography and Hidden Data Detection

Forensic lab report and supporting evidence for **WADF202 Practical Lab 4**, covering
Steghide-based embedding/extraction, hash verification, and a controlled StegSeek
password-dictionary recovery test.

**Student:** Risa Thomas Koila - C11/26/FCDF/17156
**Environment:** Kali Linux (VM), zsh shell · Steghide 0.6.0 · StegSeek 0.6

> All activity documented here was performed only on the authorised lab carrier
> image and evidence files were created within the training
> environment, as required by the lab's authorisation scope.

## Repository contents

```
.
├── README.md
├── report/
│   └── Lab4 Steganography Report.pdf    # Same report, submission-ready PDF
├── screenshots/                          # 23 screenshots, renamed by lab part/step
│   ├── Step0_01_Tool_Version_Check.png
│   ├── PartA_01_Create_Working_Directories.png
│   ├── PartA_02_Preserve_Original_Image.png
│   ├── PartA_03_Copy_And_Identify_File_Type.png
│   ├── PartA_04_Hash_Original_Image.png
│   ├── PartB_01_Draft_Secret_File_In_Nano.png
│   ├── PartB_02_Create_And_View_Secret_File.png
│   ├── PartB_03_Hash_Secret_File.png
│   ├── PartC_01_Check_Carrier_Capacity.png
│   ├── PartC_02_Embed_Secret_File_And_Hash_Stego.png
│   ├── PartD_01_Extract_And_Verify_Evidence.png
│   ├── PartE_01_Size_And_Hash_Comparison.png
│   ├── PartE_02_Header_Bytes_Comparison.png
│   ├── PartE_03_Byte_Difference_Count.png
│   ├── PartE_04_Readable_Strings_Part1.png
│   ├── PartE_05_Readable_Strings_Part2.png
│   ├── PartE_06_Keyword_Search_ICDFA.png
│   ├── PartF_01_Wordlist_And_Stegseek_Attack.png
│   ├── PartG_01_Create_Independent_Evidence_File.png
│   ├── PartG_02_Hash_Embed_And_Hash_Stego.png
│   ├── PartG_03_Extract_And_Verify_Independent_Evidence.png
│   ├── PartG_04_Custom_Wordlist_And_Stegseek_Recovery.png
│   └── PartG_05_Final_Hash_Verification.png
└── evidence/
    ├── secret.txt                 # Part B evidence note (guided exercise)
    ├── hashes.txt                 # Running SHA-256 log (Parts A–D, G)
    ├── lab4_wordlist.txt          # Part F controlled wordlist (6 words)
    ├── Risa_Koila_hidden_note.txt # Part G independent evidence note
    ├── tower_stego_lab4.bmp
    ├── student_stego.bmp
    ├── extracted/extracted_secret.txt
    ├── extracted/stegseek_recovered.txt
    ├── extracted/student_note.txt
    ├── extracted/student_recovered.txt
    └── student_wordlist.txt       # Part G controlled wordlist (5 words)
```


## What was done (summary)

| Part | Task |
|---|---|
| Step 0 | Verified Steghide and StegSeek were installed |
| A | Preserved the original carrier image read-only, copied a working file, confirmed its type with `file`, and hashed it |
| B | Created and hashed `secret.txt`, the controlled evidence note |
| C | Checked carrier capacity with `steghide info`, then embedded `secret.txt` into `tower_stego_lab4.bmp` with passphrase `1234` |
| D | Extracted the hidden file and confirmed it was byte-identical to the original via `diff -s` and SHA-256 |
| E | Compared the original and stego images by size, full-file hash, header bytes (`xxd`), byte-level diff count (`cmp -l`), and extractable text (`strings`/`grep`) |
| F | Built a 6-word wordlist containing the known password and recovered it with `stegseek` |
| G | Repeated the whole workflow independently with a self-authored note (`Risa_Koila_hidden_note.txt`) and a self-chosen password (`MyLab4Pass`), including a custom 5-word wordlist and StegSeek recovery |

Full command-by-command explanations, screenshots, and the hash table are in
`report/Lab4_Steganography_Report.pdf` (or the `.docx`).

## Key finding

Steghide's default compression and encryption meant that even though the
stego image's SHA-256 hash differed completely from the original and 1,204
individual bytes had changed, `strings`/`grep` could not recover any legible
hidden text. However, both controlled dictionary tests (Parts F and G) show
that a weak, guessable passphrase lets a tool like StegSeek recover the
hidden content in seconds regardless of that encryption - the practical
takeaway being that steganography only resists casual inspection, not a
targeted password-dictionary attack.

## Reproducing this lab

```bash
sudo apt update && sudo apt install steghide xxd binutils stegseek
mkdir -p ~/lab4/original ~/lab4/extracted && cd ~/lab4
cp ~/Downloads/_tower_original_image_for_lab.bmp original/
chmod 444 original/_tower_original_image_for_lab.bmp
cp original/_tower_original_image_for_lab.bmp .
sha256sum _tower_original_image_for_lab.bmp | tee hashes.txt
# ... see the full report for every subsequent command and explanation
```

## License / usage note

This repository is coursework submitted for assessment. The carrier image
and lab instructions are the property of the issuing course/module and are
used here only within the lab's stated authorisation (training files only).
