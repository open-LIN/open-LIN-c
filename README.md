# OPEN-LIN

[![tests](https://github.com/open-LIN/open-LIN-c/actions/workflows/tests.yml/badge.svg)](https://github.com/open-LIN/open-LIN-c/actions/workflows/tests.yml) [![MISRA C:2012 check](https://github.com/open-LIN/open-LIN-c/actions/workflows/misra.yml/badge.svg)](https://github.com/open-LIN/open-LIN-c/actions/workflows/misra.yml) [![coverage](https://github.com/open-LIN/open-LIN-c/actions/workflows/coverage.yml/badge.svg)](https://github.com/open-LIN/open-LIN-c/actions/workflows/coverage.yml)

OPEN-LIN is Local interconnect network implementation in c for embedded systems.

Implementation is done according to LIN-Spec_2.2_Rev_A.
What is done:

- Parity and checksum calculation (enhanced, classic or auto: `open_lin_data_layer_set_checksum_mode()`)
- Slave task functionality 
- Master task functionality
- Schedule tables for Master and Slaves

Features:

- Plain C
- MISRA C:2012 checked on every pull request (cppcheck MISRA addon, deviations in [MISRA.md](MISRA.md))
- Unit tests, run on every pull request: `make -C implementation/unit_test` (`SANITIZE=1` adds AddressSanitizer and UBSan, `make -C implementation/unit_test coverage` gives a coverage report)
- For Example implementation for ST32 MCU see [LIN USB Converter project](https://github.com/uCAN-LIN/LinUSBConverter)

## ToDo:

This project just started, plenty of work needs to be done, any support is welcome. For Documentation see [product-map](https://product-map.ai/app/8779b09e0916477fbd8130e61fd7af6b) or exported version [product-map-export](https://github.com/open-LIN/open-LIN-c/releases/download/doc1/Code.Feature.Hierarchy.open-LIN-c.pdf)

## Commercial support
Support can be provided by uCANDevices. Please contact ucandevices@mail.com for more details.