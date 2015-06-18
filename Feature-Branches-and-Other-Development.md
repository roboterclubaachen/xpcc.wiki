Here is a list of all feature branches with their description, contact, status and relevance:

| Feature Branch   |      Contact      |  Status | Relevance | Description |
|:---------|:-----------------:|:-------:|:---------:|-------------|
| stm32_spi_slave |  Daniel | Orphaned | Low | SPI Slave implementation on the STM32F4. We have no interface for Slave operation of SPI or I2C. |
| scons | Fabian | Orphaned | High | Refactored SCons tool for better structure. |
| mchck | Kevin | Orphaned | Low | McHck support. Experimental. |
| device_file_cleanup | Kevin | Orphaned | Medium | Device File code is not very clean, work will continue on feature/libray_builder |
| tcpip | Thorsten | Orphaned | Medium | TCP/IP backend for XPCC (the protocol). Relevant for hosted communication for robot simulation. |
| uart_dma | Niklas | Experiment | None | Experiment to see how a DMA supported IOStream could work. Will not be merged. |
| stm32f072 | Kevin | Active | Medium | Support for STM32F072 and probably other F0s. |
| stm32_cube_update | Niklas | Active | High | Better and a lot more accurate Device File Generator for STM32, and update of header files for Cube lib. |

A new way to generate the libary will be started on the `feature/library_builder` branch (very) soon. It will be significantly more difficult to merge feature branches into this new concept, it is therefore recommended to merge before.
