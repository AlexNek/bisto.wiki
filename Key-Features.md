## Key Features

- **Asynchronous Operations**: All major operations are asynchronous, ensuring optimal performance in multi-threaded environments.
- **Block-based Operations**: Asynchronous read, write, and delete operations for binary data blocks. For different needs, you can choose between compact blocks and rounded blocks.
- **Free Block Management**: Efficiently manages and reuses free blocks to minimize fragmentation and optimize storage usage.
- **Root Block Handling**: Dedicated root block for easy access to important data.
- **Journaling**: Implements a journaling system to ensure data integrity and support recovery in case of unexpected shutdowns.
- **Automatic Stream Management**: Intelligently manages file streams, opening and closing them as needed to conserve system resources.
- **Thread-Safety**: Utilizes semaphores to ensure thread-safe operations for concurrent read and write access.
- **Customizable Storage Options**: Allows configuration of various storage parameters through `StorageOptions`.
- **Logging Integration**: Supports integration with logging framework for comprehensive system monitoring.