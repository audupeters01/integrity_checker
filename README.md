# File Integrity Checker & Hash Verifier

**Console-based File Integrity Monitoring Tool**  
Software Engineering (SEN) Assignment – January 2026

**Student Information**  
- **Name**: Audu Eneshesi Peters  
- **Department**: Cybersecurity  
- **Matriculation Number**: 24/14575

## Nomenclature (Design matches Implementation 100%)

- Class: `IntegrityChecker`  
- Data file: `integrity_hashes.json`  
- Key methods:  
  - `load_tracked_files()`  
  - `save_tracked_files()`  
  - `compute_hash()`  
  - `add_file()`  
  - `verify_file()`  
  - `verify_all_files()`  
  - `list_tracked_files()`  
  - `remove_file()`  

## How to Run

```bash
python integrity_checker.py