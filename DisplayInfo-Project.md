## Overview

Bisto.DisplayInfo is an additional project within the Bisto ecosystem, designed to provide utilities for displaying information about Bisto storage files and their associated journals.

## Key Features

1. **Journal Information Display**: 
   - Reads and displays detailed information about journal files, including metadata and entries.
   - Separates and displays committed and uncommitted journal entries.

2. **Storage Information Display**:
   - Reads and displays header information from Bisto storage files.
   - Shows the free block map of the storage.

3. **File Lock Detection**:
   - Includes functionality to check if a file is locked by another process.
   - Can identify and list the processes locking a file.

## Usage
```bash
    Bisto.DisplayInfo.exe my-storage-file.bin
```
This project designed as a diagnostic or administrative tool for Bisto storage systems. It allows users to inspect the contents and state of Bisto storage files and their associated journals, which can be crucial for debugging, monitoring, and maintaining Bisto-based storage solutions.
