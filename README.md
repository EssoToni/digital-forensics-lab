# CHFI Internship Project: Digital Forensics Lab

![Forensics Lab](images/overview.png)  
*Demonstrating core digital forensics techniques: hashing, imaging, memory capture, and network analysis.*

## Overview

This project documents a hands‑on digital forensics lab conducted during a Computer Hacking and Digital Forensics Investigator (CHFI) internship. The lab covers five essential forensic domains: file integrity verification, disk and mobile hashing, chain of custody documentation, RAM capture and analysis, and network traffic capture. The goal is to demonstrate practical proficiency with industry‑standard tools and to understand the forensic principles that ensure evidence integrity and admissibility.

## Objectives

- Calculate and compare hash values to prove file integrity.
- Perform forensic imaging of a disk drive and verify embedded hashes.
- Explain and simulate hashing on mobile devices (logical acquisition and file‑level integrity).
- Define the chain of custody and create a sample tracking form.
- Capture volatile memory (RAM) using two different tools and analyse the memory image with Volatility 3.
- Capture live network traffic with Wireshark, filter for specific traffic (e.g., Google), and interpret colour‑coding.

## Tools Used

| Tool                     | Purpose                                                       |
|--------------------------|---------------------------------------------------------------|
| **Certutil** (Windows)   | Command‑line hashing (MD5, SHA‑1, SHA‑256) for file integrity |
| **FTK Imager**           | Forensic imaging of disk drives; embedded hash verification   |
| **Magnet ACQUIRE**       | Logical acquisition of mobile devices (conceptual)            |
| **HashCalc** (Android)   | File‑level SHA‑256 hashing on Android                         |
| **Magnet RAM Capture**   | Lightweight memory acquisition (raw .raw file)                |
| **Volatility 3**         | Memory analysis framework (processes, network, command line)  |
| **Wireshark**            | Live network packet capture and analysis                      |

## Lab Methodology & Results

### 1. File Integrity (Hashing)

- Created an original text file and an exact backup.
- Used `certutil` to compute MD5, SHA‑1, SHA‑256 hashes – both files had identical hashes.
- Modified the original file; hashes changed completely. Backup hashes remained unchanged.
- **Conclusion**: Hashing uniquely identifies a file; any tampering alters the hash, proving loss of integrity. This underpins chain of custody and evidence admissibility.

### 2. Hashing on Disk and Mobile

- **Disk (FTK Imager)**: Imaged an 8 GB USB drive to an E01 format. FTK Imager automatically computed and embedded MD5 and SHA‑1 hashes. Verification confirmed image integrity. After modifying the USB, new hashes differed, indicating tampering.
- **Mobile (Magnet ACQUIRE – conceptual)**: Logical acquisition of Android/iOS devices; the tool calculates hash values of the acquired data package for integrity.
- **Mobile file‑level (HashCalc on Android)**: Calculated SHA‑256 of an image file, modified the image (cropped), recalculated – hash mismatch. Proves that even small changes are detectable.

### 3. Chain of Custody

- **Definition**: A chronological, written record of evidence handling (seizure, transfer, analysis, disposition). It ensures authenticity, integrity, and legal admissibility.
- **Why important**: Admissibility in court, integrity proof, accountability tracking, defence against tampering allegations.
- **Information recorded**: Case number, description, date/time, signatures of releasing and receiving persons, purpose of transfer, hash values, final disposition.
- A sample chain‑of‑custody form (based on NIST SP 800‑86) was created and included in the project.

### 4. RAM Capture & Analysis

- **Acquisition**: Used **Magnet RAM Capture** (standalone, minimal footprint) to capture memory to a `.raw` file. For verification, calculated SHA‑256 of the image (optional). Also used **FTK Imager**’s memory capture feature.
- **Analysis with Volatility 3**:
  - `windows.info` – OS version, kernel base, system time.
  - `windows.psscan` – List processes (including terminated/unlinked ones).
  - `windows.netscan` – Network connections (none active at capture time – common in idle systems).
  - `windows.cmdline` – Full command‑line arguments for all processes.
- **Importance**: Preserves volatile data (decryption keys, running malware, open connections) that is lost on shutdown. Essential for incident response and detecting fileless malware.

### 5. Network Capture with Wireshark

- Captured live traffic while browsing to `https://www.google.com`.
- Applied filters:
  - `dns.qry.name contains "google.com"` – DNS queries.
  - `tls.handshake.extensions_server_name contains "google.com"` – TLS SNI.
- **Colour coding explained** (default Wireshark colours):
  - Light Purple – TCP traffic.
  - Light Blue – UDP.
  - Light Green – HTTP.
  - Red – Invalid/malformed or retransmissions.
  - Black – TCP problems (zero‑window, keep‑alives).

## Key Takeaways & Lessons Learned

- **Hashing is non‑negotiable** in forensics – every forensic copy must be hashed and verified.
- **Chain of custody** is more than paperwork; it is the legal backbone that makes digital evidence admissible.
- **Volatile memory** holds unique evidence not found on disk; capturing RAM before shutdown is critical.
- **Tool familiarity** – FTK Imager, Magnet RAM Capture, and Volatility 3 are industry standards; knowing their capabilities and limitations is essential.
- **Network forensics** with Wireshark provides real‑time visibility; colour‑coding speeds up analysis.
- **Documentation matters** – every step must be recorded to maintain evidentiary integrity.

## Future Improvements

- Perform a full mobile acquisition using Magnet ACQUIRE or Cellebrite UFED and analyse the extracted data.
- Integrate RAM analysis with YARA rules to detect known malware families.
- Automate hashing and integrity checking with scripts (Python/PowerShell).
- Simulate a complete incident response scenario: network capture → RAM capture → disk imaging → reporting.
- Explore Volatility 3’s advanced plugins (e.g., `windows.malfind` for injected code).

## Author

**Esso Maléki TONINZIBA**  


## License

This project is for educational purposes. All tools and methodologies are used for learning and non‑commercial forensics training. Respect all applicable laws when handling real evidence.
