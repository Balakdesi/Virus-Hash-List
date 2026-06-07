# Virus-Hash-List
# 🛡️1.4M (Raw Hash Database)

> **A zero-bloat threat intelligence database containing exactly 1,441,791 verified malware fingerprints.**

## ⚡ The Purpose
Most enterprise threat databases (like MalwareBazaar or VirusShare) lock their data behind rate limits, API keys, or force developers to parse massive 3GB+ CSV files that exhaust system memory and crash basic scripts. 

This repository solves that engineering bottleneck. It provides a highly concentrated, pure-text database containing over 1.44 million lethal malware hashes. It is entirely stripped of metadata, comments, and headers, meaning it is perfectly optimized to be loaded directly into RAM, Python sets, or SQLite databases for lightning-fast, multi-core scanning.

## 📊 Database Specifications
* **Total Records:** 1,441,791 hashes
* **Format:** MD5 (32-character strings)
* **File Structure:** Pure `.txt` (One hash per line, zero metadata)
* **Primary Threat Vectors Included:**
  * **Infostealers:** RedLine, Vidar, AgentTesla, Raccoon
  * **Remote Access Trojans (RATs):** NanoCore, Remcos, NjRAT, AsyncRAT
  * **Ransomware Payloads:** WannaCry, Phobos, LockBit
  * **Botnets & Droppers:** Emotet, TrickBot, Qakbot

## 🚀 Implementation Guide
Because this is a pure text file with no CSV bloat, you can load the entire 1.4 million hash list into a Python `set` in under 1 second. 

**Example: Python O(1) Lookup Implementation**
```python
import hashlib

def load_threat_matrix(filepath):
    """Loads 1.44 Million hashes into RAM instantly."""
    print("Loading ThreatMatrix...")
    with open(filepath, "r") as f:
        # Using a set() provides O(1) lookup speeds
        return set(line.strip().lower() for line in f if line.strip())

def scan_file(file_path, threat_database):
    """Calculates MD5 and cross-references the database."""
    md5_hash = hashlib.md5()
    with open(file_path, "rb") as f:
        for byte_block in iter(lambda: f.read(4096), b""):
            md5_hash.update(byte_block)
            
    file_fingerprint = md5_hash.hexdigest()
    
    if file_fingerprint in threat_database:
        return "[CRITICAL] Known Malware Signature Detected!"
    return "[CLEAN] File not found in database."

# Execution
KNOWN_THREATS = load_threat_matrix("14lk41791_hashes.txt")
result = scan_file("suspicious_file.exe", KNOWN_THREATS)
print(result)
