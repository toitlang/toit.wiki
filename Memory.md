Toit has a few ways to inspect the memory:

- [system.serial-print-heap-report](https://libs.toit.io/system/library-summary#serial-print-heap-report(2%2C0%2C0%2C)): prints the same report that users see when they run out of memory.
- [system.print-objects](https://libs.toit.io/system/library-summary#print-objects(2%2C0%2C0%2Cgc%2Cmarker)): prints the objects of the current process. Can be used to detect memory leaks.
- [esp32.memory-page-report](https://libs.toit.io/esp32/library-summary#memory-page-report(0%2C0%2C0%2C)): a view of the memory pages and how Toit sees them. Can be used to detect fragmentation.
- [esp32.dump-heap](https://libs.toit.io/esp32/library-summary#dump-heap(0%2C0%2C0%2C)): a complete (read "big") dump of the memory.