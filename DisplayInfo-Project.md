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

## Output example
```text
=== Journal Information ===
Journal for file: C:\Tests\Images03\test-delete.journal
Journal Description: Journal V1
Journal Version: 1
Journal Created On: 20.09.2024 22:25:25
Journal Last Modified On: 20.09.2024 22:53:07
Journal Entry Count: 34
Journal Size: 1084 bytes
Committed Entries (Info):
-----------------------------------------------------
Operation: WriteDataBlock, Offset: 80, Block Size: 1048576, Data Size: 562961, TimeOffset: 00:00:21
Operation: WriteDataBlock, Offset: 1048656, Block Size: 1048576, Data Size: 562718, TimeOffset: 00:00:21
Operation: WriteDataBlock, Offset: 2097232, Block Size: 1048576, Data Size: 562862, TimeOffset: 00:00:22
Operation: WriteDataBlock, Offset: 3145808, Block Size: 1048576, Data Size: 562467, TimeOffset: 00:00:22
Operation: WriteDataBlock, Offset: 4194384, Block Size: 1048576, Data Size: 562068, TimeOffset: 00:00:22
Operation: WriteDataBlock, Offset: 5242960, Block Size: 1048576, Data Size: 563126, TimeOffset: 00:00:22
Operation: WriteDataBlock, Offset: 6291536, Block Size: 1048576, Data Size: 562998, TimeOffset: 00:00:22
Operation: WriteDataBlock, Offset: 7340112, Block Size: 1048576, Data Size: 562717, TimeOffset: 00:00:22
Operation: WriteDataBlock, Offset: 8388688, Block Size: 1048576, Data Size: 562893, TimeOffset: 00:00:22
Operation: WriteDataBlock, Offset: 9437264, Block Size: 1048576, Data Size: 563167, TimeOffset: 00:00:22
Operation: WriteDataBlock, Offset: 10485840, Block Size: 1048576, Data Size: 554429, TimeOffset: 00:00:23
Operation: WriteDataBlock, Offset: 11534416, Block Size: 1048576, Data Size: 554682, TimeOffset: 00:00:23
Operation: WriteDataBlock, Offset: 12582992, Block Size: 1048576, Data Size: 548218, TimeOffset: 00:00:23
Operation: WriteDataBlock, Offset: 13631568, Block Size: 1048576, Data Size: 547943, TimeOffset: 00:00:23
Operation: WriteDataBlock, Offset: 14680144, Block Size: 1048576, Data Size: 547923, TimeOffset: 00:00:23
Operation: WriteDataBlock, Offset: 15728720, Block Size: 524288, Data Size: 506710, TimeOffset: 00:00:23
Operation: WriteDataBlock, Offset: 16253008, Block Size: 1048576, Data Size: 580477, TimeOffset: 00:00:23
Operation: WriteDataBlock, Offset: 17301584, Block Size: 1048576, Data Size: 580202, TimeOffset: 00:00:23
Operation: WriteDataBlock, Offset: 18350160, Block Size: 1048576, Data Size: 580857, TimeOffset: 00:00:24
Operation: WriteDataBlock, Offset: 19398736, Block Size: 1048576, Data Size: 580421, TimeOffset: 00:00:24
Operation: WriteDataBlock, Offset: 20447312, Block Size: 2097152, Data Size: 1578692, TimeOffset: 00:00:24
Operation: WriteDataBlock, Offset: 22544464, Block Size: 1048576, Data Size: 581068, TimeOffset: 00:00:24
Operation: WriteDataBlock, Offset: 23593040, Block Size: 2097152, Data Size: 1207807, TimeOffset: 00:00:24
Operation: WriteDataBlock, Offset: 25690192, Block Size: 4096, Data Size: 3596, TimeOffset: 00:00:24
Operation: DeleteDataBlock, Offset: 20447312, Block Size: 2097152, Data Size: 1578692, TimeOffset: 00:24:22
Operation: AllocateFromFree, Offset: 20447312, Block Size: 2097152, Data Size: 1207807, TimeOffset: 00:24:22
Operation: WriteDataBlock, Offset: 20447312, Block Size: 2097152, Data Size: 1207807, TimeOffset: 00:24:22
Operation: WriteDataBlock, Offset: 25690192, Block Size: 4096, Data Size: 3433, TimeOffset: 00:24:23
Operation: DeleteDataBlock, Offset: 22544464, Block Size: 1048576, Data Size: 581068, TimeOffset: 00:26:21
Operation: MergeBlocks, Offset: 20447312, Block Size: 3145728, Data Size: 3145728, TimeOffset: 00:26:21
Operation: AllocateFromFree, Offset: 20447312, Block Size: 2097152, Data Size: 1207807, TimeOffset: 00:26:54
Operation: DeleteBlockFromSplit, Offset: 22544464, Block Size: 1048576, Data Size: -1, TimeOffset: 00:26:54
Operation: WriteDataBlock, Offset: 20447312, Block Size: 2097152, Data Size: 1207807, TimeOffset: 00:26:55
Operation: WriteDataBlock, Offset: 25690192, Block Size: 4096, Data Size: 3270, TimeOffset: 00:27:41

No uncommitted entries found.

=== Header Information ===
Signature: 1397639490
Version: 1
Description: BinaryStorage V1
RootUsedBlock: 25690192
FreeBlocksTableOffset: 25694288
FreeBlocksTableEntriesPerBlock: 32
StorageFlags: UseRoundedBlockSize

=== Free Block Map ===
Offset: 22544464, Size: 1048576
```