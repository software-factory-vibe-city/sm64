# MB64 .mb64 Format

This document details the on-disk format of `.mb64` files used by Mario Builder 64.

**Key Findings:**
- Uses libcart for serialization.
- Always big-endian. Use libcart's APIs directly for reading/writing, do not implement custom byte-swapping.
- Further details on specific struct serializations will be documented after initial repository cloning and inspection.
