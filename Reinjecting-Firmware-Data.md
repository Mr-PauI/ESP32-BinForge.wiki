## Re‑injecting data into modified firmware images

By default, BinForge replaces the magic blob sequence during injection. Once modified, the resulting firmware image no longer contains the magic sequence and cannot be processed again by BinForge.

Advanced users may intentionally include the original [32‑byte magic sequence](https://github.com/Mr-PauI/ESP32-BinForge/blob/main/blobs/blob_32b.h) at the start of the injected payload. When done, the resulting firmware image remains reinjectable, allowing repeated post‑build modifications of the same image. Using this technique, the minimum usable blob size is 33 bytes (32‑byte magic sequence plus 1 byte of user data).

This behavior is deterministic and supported, but it is considered an advanced workflow. Care must be taken to ensure the magic sequence is placed at the beginning of the injected data file.