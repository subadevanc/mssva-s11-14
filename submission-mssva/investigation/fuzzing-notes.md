# Fuzzing Notes

AddressSanitizer (ASan) was used with crafted binary inputs to test
dataproc-agent behavior under edge cases.

When `DATAPROC_FAST=1` was enabled, ASan detected a heap buffer overflow in
`memory.c:process_record`. The issue occurs due to copying more bytes than
were allocated for the payload.

This confirms that FAST_MODE introduces unsafe memory behavior that is not
visible through normal execution or telemetry.
