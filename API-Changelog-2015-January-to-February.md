Contact: Niklas

## Documentation

The doxygen documentation has been made aware of the [platform specific documentation](http://develop.xpcc.io/api/group__platform.html).
However, since doxygen cannot properly deal with multiple classes of the same name, as would be present in the platform namespaces (`xpcc::attiny`, `xpcc::atmega` and `xpcc::stm32`) it is currently limited to one device per namespace.
We chose to document the ATtiny85, ATmega328p and STM32F407vg, since those are the ones we found most helpful.

It is planned to write a custom way of generating the documentation so that all available devices can be shown at the same time.


## Continuous Integration

We have integrated Travis CI which runs unittest and compiles all examples.
As you can see it passes:

[![Build Status](https://travis-ci.org/roboterclubaachen/xpcc.svg?branch=develop)](https://travis-ci.org/roboterclubaachen/xpcc)


## Developer Blog

The [xpcc developer's blog](http://blog.xpcc.io) will provide in-depth articles on certain xpcc features and describe their implementation.
The blog is hosted on Github and the source is [available here](https://github.com/roboterclubaachen/xpcc-blog).


## Architectures

- an [ADC interface](http://develop.xpcc.io/api/classxpcc_1_1_adc.html) has been created,
- a [generic ADC oversampler class](http://develop.xpcc.io/api/classxpcc_1_1_adc_sampler.html) using this interface has been added,
- the ATtiny device family received an [ADC implementation](http://develop.xpcc.io/api/classxpcc_1_1attiny_1_1_adc.html),
- AVR SPI implementation can be parameterized on using coroutine vs. busywaiting: `spi.at90_tiny_mega.0.busywait = true`
- `XPCC__CPU_HOSTED` is replaced by `XPCC_OS_HOSTED`, similarly `XPCC__CPU_AMD64`, `XPCC__CPU_I386` and `XPCC__CPU_CORTEX_A7` were added to properly declare CPU type
- The STM32 I2C driver has been extensively debugged and has been successfully fixed (hopefully)

The `std::initializer_list` for AVR has been added to our stdc++ library.
(Relates to [this issue](https://github.com/roboterclubaachen/xpcc/issues/20).)


## Software Timers

As the result of a [feature request](https://github.com/roboterclubaachen/xpcc/issues/17) `xpcc::Clock`, `xpcc::Timestamp`, `xpcc::Timeout` and `xpcc::PeriodicTimer` have been extended to 32bits for a time range of 24 days (at millisecond resolution) without an overflow.
The 16bit equivalents for short times are `xpcc::ShortTimestamp`, `xpcc::ShortTimeout` and `xpcc::ShortPeriodicTimer`, with a time range of 32 seconds at millisecond resolution.

The new classes are complete specializations of  `xpcc::GenericTimestamp<T> `, `xpcc::GenericTimeout<Clock, TimestampType>` and `xpcc::GenericPeriodicTimer<Clock, TimestampType>`. This means no more unnecessary **`<>`** behind the class (previously `xpcc::Timeout<>`).

The API has been changed to disconnect timer logic from code execution via the new `execute()` function, which allows correct use of the `isExpired()` function.

Updated documentation can [be found here](http://develop.xpcc.io/api/group__software__timer.html).


## Device Drivers

A couple more device driver have been rewritten for use with coroutines and register classes.

Here is an up-to-date list:

- [SSD1306 OLED display](http://develop.xpcc.io/api/classxpcc_1_1_ssd1306.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/display/ssd1306.hpp))
- [HMC6343 inertial sensor](http://develop.xpcc.io/api/classxpcc_1_1_hmc6343.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/hmc6343.hpp))
- [LIS302DL accelerometer](http://develop.xpcc.io/api/classxpcc_1_1_lis302dl.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/lis302dl.hpp))
- [LIS3DSH accelerometer](http://develop.xpcc.io/api/classxpcc_1_1_lis3dsh.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/lis3dsh.hpp))
- [TMP102 temperature sensor](http://develop.xpcc.io/api/classxpcc_1_1_tmp102.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/temperature/tmp102.hpp))
- [BMP085 pressure sensor](http://develop.xpcc.io/api/classxpcc_1_1_bmp085.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/pressure/bmp085.hpp))
- [HCLAx pressure sensor](http://develop.xpcc.io/api/classxpcc_1_1_hcla_x.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/pressure/hclax.hpp))
- [Generic I2C EEPROM driver](http://develop.xpcc.io/api/classxpcc_1_1_i2c_eeprom.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/storage/i2c_eeprom.hpp)) (untested!)
- [TCS3414 color sensor](http://develop.xpcc.io/api/classxpcc_1_1_tcs3414.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/color/tcs3414.hpp)) *new*
- [IGT3200 gyroscope](http://develop.xpcc.io/api/classxpcc_1_1_itg3200.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/itg3200.hpp)) *new*
- [HMC58X3 magnetometer](http://develop.xpcc.io/api/classxpcc_1_1_hmc58x3.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/hmc58x3.hpp)) *new*


## Coroutines

`xpcc::NestedCoroutines` are no longer context protected, and therefore do not require a unique pointer as the first argument ([commit](https://github.com/roboterclubaachen/xpcc/commit/7c39bfc)).
The protection was removed to improve performance and because the syntax confused users.
All usages (mostly device drivers) were refactored.

Completely independent coroutines were added with the `xpcc::Coroutines` class ([commit](https://github.com/roboterclubaachen/xpcc/commit/afdb734)).

Mutual exclusion now has to be done the "classical" way with a mutex or semaphore.

Documentation on both types can [be found here](http://develop.xpcc.io/api/group__coroutine.html).


## Building

The `generated_platform_*` folder has been moved out of `src/xpcc/architecture` and into the targets build folder to allow for concurrent building of two projects accessing the same xpcc repository (again).

This is in preparation for the library builder from @dergraaf, which is **hotly anticipated**. (*poke*, *poke*, *poke* @dergraaf).

For the user/developer nothing changes.


## XPCC (the protocol)

Related [issue on case-sensitivity](https://github.com/roboterclubaachen/xpcc/issues/21) in the XPCC xml files.

#### Enums

can now be weakly- or strongly-typed, and may have an underlying type:

```xml
<enum name="Awesome Name" underlyingType="uint8_t" typed="strong">
	<description>Even more awesome description.</description>
	<element name="One" description="FIRST!1!!"/>
	<element name="Two" description="SECOND!1!!"/>
	...
</enum>
```

This will be translated to the appropriate C++ and Java equivalent.
In addition, the stream operators for these enum have been overloaded, so that any generated enum can now be output directly without the use of the `enumToString()` method.

#### Postman with Coroutines

The (in-)famous xpcc Postman can now service actions as coroutines.

In your component description simply declare the call to be a `coroutine` and the postman will call it as such.
The simple "classical" callbacks may be explicitly declared as well, however, they are set by default if no declaration is done.

```xml
<component name="Switch Point" extends="component">
		<actions>
			<action name="coroutine one" id="0x01" call="coroutine"/>
			<action name="coroutine two" id="0x02" parameterType="Bool" returnType="Bool" call="coroutine"/>
			<action name="simple" id="0x03" parameterType="Bool" call="simple"/>
			<action name="default is simple" id="0x04"/>
			...
		</actions>
		...
	</component>
```

In your component class, the coroutines have the following signature and can be implemented like any other coroutine.
(Your component class still needs to inherit from a Coroutine class of course.)

```cpp
xpcc::ActionResponse< void >
actionCoroutineOne();

xpcc::ActionResponse< packet::Bool >
actionCoroutineTwo(const packet::Bool &boolean);

void
actionSimple(const xpcc::ResponseHandle &handle, const packet::Bool *boolean);

void
actionDefaultIsSimple(const xpcc::ResponseHandle &handle);
```

Notice that for coroutine callbacks the parameter payload is given as a reference, but for simple callbacks it is currently given as a pointer. The latter will be changed to a reference too in the future.

The implementation can return a negative or positive response (with payload) and the postman will take care to send it:

```cpp
CO_RETURN(xpcc::Response::Negative);	// negative response
CO_RETURN(xpcc::Response::Positive);	// positive response

CO_RETURN(true);	// positive response with payload Bool
```

This will prevent the user from forgetting to send a response at all. Negative responses with payload are not allowed (nor possible).

**The Postman now has an `update()`  method, which needs to be added to the main loop if any actions are to be serviced as coroutines!**

#### Custom namespaces

Previously, the default namespace of all generated communications was `robot::*`. This was inappropriate for use outside of robotic application, so now this default namespace can be explicitly overridden with a custom one.

This is currently only implemented for the C++ generator and must be invoked explicitly in the `SConstruct` file:

```python
# generate communication stubs
files.sources += env.XpccCommunication(
		communicationDefinition,
		dtdPath = communicationDtdPath,
		path='communication',
		namespace='custom')
```

This will place all generated communications into the `custom::` namespace.


## Device Files

A new device file for the STM32F401RE was added.

A (empty) windows device file has been added, so that compiling for hosted is theoretically possible.

Work is in progress on the branch `feature/stm32_cube_update` to update the device file generator to source the new, more consistent STM32 memory maps for our device files.