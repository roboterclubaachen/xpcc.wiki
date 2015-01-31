# xpcc API Changelog June-December '14

Contact: Niklas

## Documentation

Has been updated, but is missing all architecture documentation, which has to be generated and were not sure yet, what the best way to do this is.

The new (unfinished) xpcc page [is available here](http://develop.xpcc.io).
The API documentation of the develop branch [is available here](http://develop.xpcc.io/api).

## Virtual Machine

We build a [virtual machine managed by Vagrant](https://github.com/roboterclubaachen/rca-vm/), which contains all the tools for compiling xpcc.
If you have VirtualBox and Vagrant installed, you may simply boot the VM like this:

``` bash
cd xpcc
vagrant up
vagrant ssh
cd /vagrant/xpcc
```

and then compile whatever you want:

```bash
cd examples/avr/gpio/blinking
scons
```

## File Structure

A lot of code has been moved or deleted in preparation of the very much anticipated library builder by @dergraaf.

The following has been removed:

- `architecture/avr` (unsupported Xmega)
- `architecture/cortex_m3` (unsupported STM32F1, LPC13 and LPC17)

The following has been moved or renamed:

- `architecture/peripheral` ~> `architecture/interface`
- `architecture/plaform/xml` ~> `architecture/platform/devices`
- `architecture/platform/perihperal` ~> `architecture/platform/driver`
- `architecture/platform/core` ~> `architecture/platform/driver/core`
- several drivers in `driver` have been moved into their correct folder.
- `architecture/platform/perihperal/xyz/software` ~> `architecture/platform/perihperal/xyz/generic`

Weird stuff:

- A "TIPC" implementation, which is not actually a TIPC implementation for embedded, but a backend to the xpcc communication, exclusive to Linux.
- A "TCP/IP" implementation which is not actually a TCP/IP stack for embedded, but another backend to the xpcc communication.

Not completely sure where to put this weird stuff or why it is named that way.

## Baudrate generators

You specify the desired baudrate and acceptable deviation tolerance and the compiler will calculate the best fitting prescaler values given the current clock tree configuration or if the nearest value is out of tolerance, it will show you the nearest generatable baudrate.
Please be aware that no calculation happens during run-time, only the compile-time calculated prescaler values are copied from flash into memory.

```c++
Uart::initialize<systemClock, 115200>();  // 1% default tolerance
Spi::initialize<systemClock, Mhz20>();    // 5% default tolerance
I2c::initialize<systemClock, xpcc::I2cMaster::Baudrate::Standard>();    // 5% default tolerance
```

You may also explicitly declare your required tolerance:

```c++
Uart::initialize<systemClock, 115200, xpcc::Tolerance::TwoPercent>();
Spi::initialize<systemClock, Mhz20, xpcc::Tolerance::Exact>();
Spi::initialize<systemClock, Mhz20, xpcc::Tolerance::DontCare>();  // best effort, whatevs
```

All platform implementations have been updated accordingly.

## Coroutines

We have a stackless coroutine implementation now, which was the missing piece in the puzzle for enabling cooperative multitasking for all device drivers (and probably even more fields of application).
Coroutine allow nesting, either inside their own class or outside classes.
More information on our coroutines [is available here](http://develop.xpcc.io/api/group__coroutine.html#details).

Our implementation require you subclass `xpcc::co::NestedCoroutine<levels>` and implement your coroutines in this class.
Since these classes are stackless, the same limitations on using local variables apply as in Protothreads.
Nested Coroutines are mutually exclusive, so only one coroutine of one class can run at the same time.
You can subclass `xpcc::co::Coroutines<number_of_methods>` for independent coroutines.

Example from TMP102:

```c++
xpcc::co::Result<bool>
xpcc::Tmp102<I2cMaster>::startConversion()
{
	CO_BEGIN();

	config_msb.set(Config1::OneShot);

	if ( CO_CALL(writeConfiguration(2)) )
	{
		config_msb.reset(Config1::OneShot);
		CO_RETURN(true);
	}

	CO_END_RETURN(false);
}
```

Coroutines are used to implement all device drivers, which require non-blocking bus access.
Examples of updated, working device drivers are:

- [SSD1306 OLED display](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/display/ssd1306.hpp)
- [HMC6343 inertial sensor](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/hmc6343.hpp)
- [LIS302DL accelerometer](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/lis302dl.hpp)
- [LIS3DSH accelerometer](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/lis3dsh.hpp)
- [TMP102 temperature sensor](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/temperature/tmp102.hpp)
- [BMP085 pressure sensor](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/pressure/bmp085.hpp)
- [HCLAx pressure sensor](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/pressure/hclax.hpp)
- [Generic I2C EEPROM driver](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/storage/i2c_eeprom.hpp) (untested!)

More drivers will be rewritten and tested in the future.


## Spi Interface

We now have a [new Spi interface](http://develop.xpcc.io/api/classxpcc_1_1_spi_master.html), which allows non-blocking access using Coroutines, and avoids bus access collisions by use of mutual exclusion.
In addition, every device driver may have a configuration method, which allows the user to reconfigure the SPI bus before every transaction.
This design allows two or more device drivers with different bus requirements (Mode, Speed, DataOrder) to share the same SPI bus completely transparently.

Removed:

- `SpiMaster` transaction object interface and software implementation.

Renamed:

- `SpiSimpleMaster` ~> `SpiMaster`.
- `uint8_t writeReadBlocking(uint8_t)` ~> `uint8_t transferBlocking(uint8_t)`
  (Overloaded with `void transferBlocking(uint8_t*, uint8_t*, std::size_t)`)

Added:

- `uint8_t transfer(uint8_t)` as a fast static coroutine,
- `void transfer(uint8_t*, uint8_t*, std::size_t)` as a fast static coroutine,
- `uint8_t aquire(void*)` not to be called directly by device driver!,
- `uint8_t release(void*)` not to be called directly by device driver!,
- `SpiDevice` base class, which every spi device driver must inherit from.

The [SpiDevice class](http://develop.xpcc.io/api/classxpcc_1_1_spi_device.html) adds the following functionality:

- `void attachPerihperalConfiguration(Spi::Configuration_t)` allows attaching a configuration callback to device driver, @see `I2cDevice`,
- `bool aquireMaster(void*)` to wait for exclusive bus access,
- `bool releaseMaster(void*)` to release bus access.

All SPI implementations have been updated accordingly.  
All Device Drivers previously using the `SpiSimpleMaster` interface remain in working order, however, do not have any of the above features, and should not be used together with the new device drivers.

Examples of both the I2C and SPI interface can be seen in the [Lis3xx transport layer](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/lis3_transport_impl.hpp##L105).


## Hosted and more Device Files

We added a whole bunch of AVR AT90, ATtiny, ATmega, ATxmega [device files](https://github.com/roboterclubaachen/xpcc/tree/develop/src/xpcc/architecture/platform/devices).

The target implementations for hosts `linux` and `darwin` are now also generated using device files and makes use of the identical platform generation code as for microcontrollers.  
Therefore there is no more `architecture/hosted` folder, as the entire implementations have been moved into the matching subfolders of `architecture/driver`.

## Value Animations

We have some basic animation classes for [linear interpolation between key frames](http://develop.xpcc.io/api/group__animation.html).
[Here is an example](https://github.com/roboterclubaachen/xpcc/tree/develop/examples/stm32f4_discovery/timer) for fading some LEDs in a fancy way, but it can be applied to many values.

## Project Parameter

are somewhat working.
You may now specify your parameters in your `project.cfg` in the section `[parameters]`, which follows the naming scheme `type.name.instance.parameter`:

```
[parameters]
uart.at90_tiny_mega.0.tx_buffer = 200
uart.at90_tiny_mega.0.rx_buffer = 100
```

## Typesafe Bit Flags

A new typesafe way of interacting with bit flags was required.
During the past, @ekiwi improvised with the `ENUM_FLAGS()` [macro](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/architecture/utils.hpp##L144), which overloaded the operators `&`, `|` and `^` for enum classes.

This idea has been extended now and allows fully typesafe (and compile-time) declaration of register values.
This API should be used in all external device drivers from now on.

Here is an [example (TMP102)](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/temperature/tmp102.hpp##L41):

```c++
enum class
Config1 : uint8_t
{
	OneShot = Bit7,
	// Resolution Value 6:5
	// Fault Queue Configuration 4:3
	Polarity = Bit2,
	ThermostatMode = Bit1,
	ShutdownMode = Bit0,
};
XPCC_FLAGS8(Config1);
typedef Value< Config1_t, 2, 5 > Resolution_t;

enum class
Config2 : uint8_t
{
	Alert = Bit5,
	ExtendedMode = Bit4,
};
XPCC_FLAGS8(Config2);

enum class
ConversionRate : uint8_t
{
	Hz0_25 = 0,
	Hz1 = Bit0,
	Hz4 = Bit1,
	Hz8 = Bit1 | Bit0,
};
typedef Configuration< Config2_t, ConversionRate, (Bit1 | Bit0), 6 > ConversionRate_t;

typedef FlagsGroup< Config1_t, Config2_t > Register_t;
```

Here we have two Registers (Config1 and Config2), which have single bits, as well as a 2 bit value field and a 2 bit configuration field.
A value field may contain any anonymous combination of bits in its range, but a configuration field only explicit combinations of bits.

The `XPCC_FLAGS8(EnumClass)` is a shortcut for `typedef xpcc::Flags8< EnumClass > EnumClass_t` and some operator overloading magic.

This allows to interact with the enum class values as if they were integers:

```c++
Config1_t config1 = Config1::OneShot | Config1::Polarity;
config1 &= ~Config1::ShutdownMode;
```

But it is recommended to use the convenience functions for most bit operations as they are easier to write and read:

```c++
config1.set(Config1::ShutdownMode);
config1.reset(Config1::ThermostatMode);
config1.update(Config1::Polarity, true/false);  // sets or resets the bit flags

bool result = config1.all(Config1::Polarity);   // is Polarity set?
result = config1.none(Config1::Polarity);   // is Polarity not set?

config1.set(Config1::ShutdownMode | Config1::ThermostatMode);  // also works for multiple bits
result = config1.all(Config1::Polarity | Config1::OneShot);    // only true if all bits are set
result = config1.any(Config1::Polarity | Config1::OneShot);    // only true if any bits are set
result = config1.none(Config1::Polarity | Config1::OneShot);    // only true if none of the bits are set
```

However, the entire access is typesafe, so setting the `Alert` bit in Config1 is not possible:

```c++
config1 |= Config2::Alert;	// does not compile!
```

The same typesafe ideas have been implemented in the Configuration and Value classes:

```c++
Resolution_t::set(config1, 2);		// clears and sets the resolution field in config1

Config2 config2 = ConversionRate_t(ConversionRate::Hz8);   // bit shifts and masks automatically
ConversionRate_t::reset(config2);   // clears the field
ConversionRate rate = ConversionRate_t::get(config2);   // returns the shifted values
```

All values that can be computed at compile time are computed at compile time. The classes explicitly support that (everything is `constexpr`).

The variadic template class `FlagsGroup` allows you group several flags together and cast them into a common type:

```c++
Register_t reg = Config1::OneShot;	// or
reg = config2;
```

However, these type may not be modified anymore, because there is no knowledge on which Flags correspond to  the values.

If you want to access the unterlying type of any of the above, you may do so:

```c++
uint8_t raw = config2.value;
raw = ConversionRate_t(ConversionRate::Hz4).value;
```

Similarly you may also explicity construct a typesafe value with the underlying type:

```c++
config1 = Config1_t(0x42);
```

Please note that you may now overload methods by Flags type:

```c++
write(Config1_t config);
write(Config2_t config);

... write(Config1::OneShot | Resolution_t(2)); // calls method ##1
... write(Config2::Alert | ConversionRate_t(ConversionRate::Hz0_75)); // calls method ##2
```

Since this is pretty new, bit flags have only been used in device drivers, not yet for any microcontroller implementations (where they would have the most impact).
There is also [no complete documentation yet](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/architecture/interface/register.hpp), and some details will probably change in the future.
It also uses some advanced C++ features (variadic templates, constexpr functions) which require GCC 4.8 (specifically: constructor inheritance).
You may [look at the unittest](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/architecture/interface/test/register_test.cpp##L81), which should include all possible operations of these classes.

I have plans to write a memory map code generation tool, so that the creation of the code is not so annoying.
There are some sensors with quite extensive memory maps, which can take a unnecessary long time to translate from datasheet to code.
It should also work with microcontroller memory mappings.