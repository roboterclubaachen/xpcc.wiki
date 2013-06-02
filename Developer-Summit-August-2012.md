Developer Summit
================

Format
------

Use reStructuredText for formatting text in documentation.

Doxygen not very useful for non-code documentation.
Installation, use of, examples, etc. should be done in HTML with a good CSS.
See xpcc-doc repository.

Git-Flow
--------

On merge from develop to release, more extensive testing should be done.
Standard test breakout board?

Namespaces
----------

- avr32
- stm32
- at91
- lpc
- atmega
- xmega

[done]

New Folder Structure
--------------------

	.
	├── architecture
	│   ├── platform
	│   │   ├── linker
	│   │   ├── core
	│   │   │   ├── avr
	│   │   │   ├── avr32
	│   │   │   ├── cortex-m0
	│   │   │   │   ├── st
	│   │   │   │   ├── nxp
	│   │   │   │   └── generic
	│   │   │   ├── cortex-m3
	│   │   │   └── cortex-m4
	│   │   └── peripheral
	│   │       ├── uart
	│   │       │   ├── lpc11_13
	│   │       │   ├── lpc1700
	│   │       │   ├── avr
	│   │       │   └── generic
	│   │       ├── spi
	│   │       ├── i2c
	│   │       ├── (memory_controller (better name? external_memory))
	│   │       ├── can
	│   │       ├── timer
	│   │       ├── wdt
	│   │       ├── gdio
	│   │       ├── (dma)
	│   │       ├── adc
	│   │       ├── (dac)
	│   │       ├── (interrupt)
	│   │       ├── flash
	│   │       ├── (usb)
	│   │       ├── (clock)
	│   │       ├── (sdio)
	│   │       ├── (ethernet)
	│   │       ├── (rng)
	│   │       └── (crypto)
	│   └── interfaces (was driver)
	│       └── clock, uart, spi, etc.
	└──  processing (was workflow)

[processing has been renamed]

Interfaces
----------

Common interface classes only visible for doxygen, use preprocessor to remove class inheritance during compilation.
Every interface class has an initialize() method, that must be called first for proper operation.
Further configuration for a specific purpose is done by calling configure{Purpose}(multiple parameters) methods.
Simply changing parameters is done by calling set{Parameter}(parameter) methods.
To clear or reset interrupt flags use acknowledgeInterruptFlag() since it describes the intention, rather than a hardware status change, which is specific to the implementation.

Uart, Buffered and Non-Buffered
-------------------------------

	void
	initialize(baudrate, irq_level, mapping, ...); (recommendation)

	void
	setBaudrate(); (optional)

	void
	writeBlocking(uint8_t);

	void
	writeBlocking(const uint8_t *, std::size_t);

	// asynchronous
	bool
	read(uint8_t &);

	std::size_t
	read(uint8_t *, std::size_t);

	bool
	write(uint8_t);

	std::size_t
	write(const uint8_t *, std::size_t);

	bool
	isWriteFinished();


Spi Master
----------

	void
	initialize(mode, prescaler, mapping, ...); (recommendation)

	void
	setMode(mode); (optional)

	uint8_t
	writeReadBlocking(uint8_t);

	void
	writeBlocking(uint8_t);

	// asynchronous
	bool
	write(uint8_t);

	uint8_t
	getResult();

	bool
	isFinished();


Spi Master Block
----------------

	void
	initialize(mode, prescaler, mapping, ...); (recommendation)

	void
	setMode(mode); (optional)

	bool
	start(uint8_t * tx, uint8_t * rx, std::size_t length, enum class buff_opt);

	bool
	isFinished();


I2C Delegate
------------

is okay, restructure Starting, Reading, Writing struct to reduce size on 32bit systems.
started() -> starting().

[done]

GPIO
----

GPIO__INPUT template update for AVR mapping
set() -> setOutput(), and
reset() -> setInput().

CAN
---

	initialize(bitrate, irq, mapping, ...); (recommendation)

	setFilter(id, mask); (recommendation)

	setMode(mode); (optional)

for remaining functions, see
/architecture/platform/cortex_m3/stm32/can/can_1.hpp


WDT
---

	initialize(...); (recommendation)

	reset();


Timer Recommendation
--------------------

	void
	initialize();

	void
	setPrescaler();

	void
	start();

	getValue();
	setValue();

	configureInputChannel();
	configureOutputChannel();

	setCompareValue(channel, value);
	getCompareValue(channel);

/cortex_m3/stm32/timer/timer_1.hpp
setMode() method has to be renamed.


Flash
-----

Really important for reading values stored in flash on AVR.
Reading flash on ARM is simply done by dereferencing a pointer.
Writing should be used for bootloaders and emulated eeprom.

	erasePage();
	writePage();
	readPage();
	isPageErased();


USB
---

Driver for a UART emulation.
Perhaps multiple virtual channels via UART protocol.


ADC
---

	initialize();
	setPrescaler();
	setChannel();
	startConversion();
	isConversionFinished();
	getResult();
