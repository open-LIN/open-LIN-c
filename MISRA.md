# MISRA C:2012

The library sources (`open_lin_*.c`, `open_lin_*.h`) are checked against MISRA C:2012 on every pull
request with the [cppcheck](https://cppcheck.sourceforge.io/) MISRA addon (CI job *MISRA C:2012
check*). Any finding that is not listed below fails the job.

Run it locally:

```sh
cppcheck --std=c99 --enable=style --addon=misra --suppressions-list=misra/suppressions.txt \
         --suppress=missingIncludeSystem --error-exitcode=1 -I. open_lin_*.c
```

The cppcheck addon covers the rules that can be checked automatically; it is not a full MISRA
compliance review. The test code in `implementation/` is not checked.

## Deviations

| Rule | Where | Why |
|---|---|---|
| 2.3, 2.4, 2.5 | `open_lin_transport_layer.h`, `open_lin_types.h`, `open_lin_master_data_layer.h` | Public API: types and macros meant for applications (LIN service IDs, NAD values, frame size limits, `OPEN_LIN_NET_INIT_MASTER_TABLE`). The library itself does not use all of them. |
| 8.7 | whole library | The library is an API: its external functions are called by applications, so they cannot have internal linkage, even when nothing inside the library calls them. Suppressed library-wide because newer cppcheck versions report this rule for the whole program, without a file. |
| 8.11 | `open_lin_network_layer.c` | `open_lin_id_translation_tab` (with `OPEN_LIN_DYNAMIC_IDS`) is defined by the application. Its length is the slot table length passed to `open_lin_net_init*()`. |
| 11.5 | `open_lin_network_layer.c` | The slot lookup walks the table with a byte stride, so it accepts both plain slot tables and master schedule tables where the slot sits inside a bigger item. Item size and slot offset come from `sizeof` / `offsetof`, so alignment is preserved. |
| 11.3 | `open_lin_transport_layer.c` | Diagnostic frame bytes are read through `t_open_lin_sf_request`, a struct of byte-sized fields that matches the LIN single-frame layout. |

## Not covered by the deviations

Fixed in the code instead: essential type mismatches (10.4), multiple exits (15.5), modified
parameter (17.8), unused return value (17.7), switch clause without final `break` (16.3), object
used in one function only (8.9), missing declaration (8.4), integer-to-pointer cast (11.4),
pointer arithmetic (18.4, now array indexing).
