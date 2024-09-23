There are some projects depends on BinaryStorage: DisplayInfo,Demo,Tests, Performance test.
![image](docu/images/projs-depends.png)

BinaryStorage is built on several key components:
![image](docu/images/BinaryStorage.png)

1. **BinaryStorageHeader**: Manages metadata about the storage file.
   - Stores critical information like file version, root block address, and storage flags.
   - Provides methods to read from and write to the stream, ensuring data consistency.

2. [**FreeBlocksManager**](docu/freeblocksmanager.md): Handles allocation and deallocation of storage blocks.
   - Manages a list of free blocks to optimize space usage.
   - Implements algorithms for efficient block allocation and deallocation.
   - Helps prevent fragmentation and improves overall storage efficiency.
   - Merge adjacent blocks when found.

3. [**JournalManager**](docu/journalmanager.md): Provides journaling capabilities for data integrity.
   - Logs operations before they are committed to the main storage.
   - Enables recovery in case of unexpected shutdowns or crashes.
   - Ensures ACID (Atomicity, Consistency, Isolation, Durability) properties for storage operations.

4. **BlockUtils**: Utility methods for working with storage blocks.
   - Provides helper functions for reading and writing block headers.
   - Implements block size calculations and other block-related operations.

5. [**FileStreamProvider**](docu/filestreamprovider.md): Manages file streams for the storage system.
   - Centralizes the creation and management of file streams.
   - Implements lazy initialization of streams to conserve resources.
   - Handles stream disposal and cleanup.

These components work together to provide a robust, efficient, and reliable binary storage system. The BinaryStorage class orchestrates these components, managing concurrent access through semaphores and implementing high-level operations like reading, writing, and deleting data blocks.


The system uses a combination of semaphores for thread synchronization and timer for managing stream inactivity.