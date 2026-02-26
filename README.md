# D1T-Tool
Document Integrity Tracking Tool
D1T-Tool Directory Integrity Tracking Tool

  ----------------------------------------
  OVERVIEW
  ----------------------------------------
  D1T-Tool is a lightweight desktop-based
  file integrity monitoring system
  designed to detect unauthorized changes
  in selected folders. The tool uses
  SHA-256 hashing to generate a baseline
  of file fingerprints and compares them
  against real-time or on-demand scans.

  The system consists of: - Python backend
  (d1t_tool.py) - C# Windows Forms
  frontend (MainForm.cs)
  ----------------------------------------

OBJECTIVE

The purpose of D1T-Tool is to provide a simple and efficient file
integrity verification mechanism for academic, organizational, and
personal use.

  ----------------------------------------
  FEATURES
  ----------------------------------------
  1. Baseline Creation - Generates SHA-256
  hash for each file - Stores baseline in
  structured format

  2. Integrity Checking - Detects modified
  files (hash changed) - Detects added
  files (new file) - Detects deleted files
  (missing file)

  3. Real-Time Monitoring - Uses watchdog
  for real-time folder monitoring

  4. Report Generation - Generates
  structured integrity reports - Preserves
  original hash values for audit purposes

  5. Windows Authentication - Uses system
  username for restricted actions
  ----------------------------------------

HOW TO USE

Step 1: Select a folder to monitor 
Step 2: Update baseline 
Step 3: Check integrity 
Step 4: Enable monitoring (optional) Step 5: Generate report

  ----------------------------------------
  SECURITY APPROACH
  ----------------------------------------
  - Uses SHA-256 cryptographic hashing -
  Preserves baseline for audit tracking -
  Detects tampering without modifying user
  files

  ----------------------------------------

LIMITATIONS

-   Designed for local folder monitoring
-   Requires baseline before integrity checking

  ----------------------------------------
  FUTURE IMPROVEMENTS
  ----------------------------------------
  - Encrypted baseline storage - Database
  integration - Email notification
  system - Web dashboard integration

  ----------------------------------------

DEVELOPER

Danyal Final Year Project – File Integrity Monitoring System
