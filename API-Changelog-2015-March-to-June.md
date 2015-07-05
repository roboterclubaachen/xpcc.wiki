Contact: Niklas

## Summary

- the [GPIO interface](http://xpcc.io/api/structxpcc_1_1_gpio.html#a686abf36d8fbbde7a7a26d50b567e50b) received direction information, both at compile time as well as at runtime,
- xpcc has been successfully tested on the AVR AT90CAN, LPC1115, STM32F100 and STM32F101 microcontrollers,
- the I2cMaster and SpiMaster will automatically decide when to call the configuration handler,
- the I2cDevice and I2cTransaction classes have been adapted so that their usage in the device drivers is significantly simpler now,
- our first pull request: [Christian Menard](https://github.com/chrism333) contributed the PCA9658 device driver!,
- more device drivers added or rewritten,
- Coroutines have been renamed to Resumable Functions which more accurately describes their application,
- new features have been added to XPCC (the protocol).
- new blog post [Computing and Asserting Baudrates at Compile Time](http://blog.xpcc.io/2015/06/08/computing-and-asserting-baudrate-settings-at-compile-time/)
- a better way to convert the STM32 Cube files into our Device Files has been implemented.


## Device Drivers

A couple more device driver have been rewritten for use with resumable functions and register classes.

Here is an up-to-date list:

- [SSD1306 OLED display](http://develop.xpcc.io/api/classxpcc_1_1_ssd1306.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/display/ssd1306.hpp))
- [HMC6343 inertial sensor](http://develop.xpcc.io/api/classxpcc_1_1_hmc6343.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/hmc6343.hpp))
- [LIS302DL accelerometer](http://develop.xpcc.io/api/classxpcc_1_1_lis302dl.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/lis302dl.hpp))
- [LIS3DSH accelerometer](http://develop.xpcc.io/api/classxpcc_1_1_lis3dsh.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/lis3dsh.hpp))
- [TMP102 temperature sensor](http://develop.xpcc.io/api/classxpcc_1_1_tmp102.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/temperature/tmp102.hpp))
- [BMP085 pressure sensor](http://develop.xpcc.io/api/classxpcc_1_1_bmp085.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/pressure/bmp085.hpp))
- [HCLAx pressure sensor](http://develop.xpcc.io/api/classxpcc_1_1_hcla_x.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/pressure/hclax.hpp))
- [Generic I2C EEPROM driver](http://develop.xpcc.io/api/classxpcc_1_1_i2c_eeprom.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/storage/i2c_eeprom.hpp)) (untested!)
- [TCS3414 color sensor](http://develop.xpcc.io/api/classxpcc_1_1_tcs3414.html) ([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/color/tcs3414.hpp))
- [ITG3200 gyroscope](http://develop.xpcc.io/api/classxpcc_1_1_itg3200.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/itg3200.hpp))
- [HMC5843 magnetometer](http://develop.xpcc.io/api/classxpcc_1_1_hmc5843.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/hmc5843.hpp))
- [HMC5883L magnetometer](http://develop.xpcc.io/api/classxpcc_1_1_hmc5883l.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/inertial/hmc5883l.hpp))
- [LM75 temperature sensor](http://xpcc.io/api/classxpcc_1_1_lm75.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/temperature/lm75.hpp)) *new*
- [TMP175 temperature sensor](http://xpcc.io/api/classxpcc_1_1_tmp175.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/temperature/tmp175.hpp)) *new*
- [DS1631 temperature sensor](http://xpcc.io/api/classxpcc_1_1_ds1631.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/temperature/ds1631.hpp)) *new*
- [VL6180 ToF distance sensor](http://xpcc.io/api/classxpcc_1_1_vl6180.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/position/vl6180.hpp)) *new*
- [PCA9658 PWM controller](http://xpcc.io/api/classxpcc_1_1_pca9685.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/pwm/pca9685.hpp)) *new*
- [PCA9535 IO expander](http://xpcc.io/api/classxpcc_1_1_pca9535.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/gpio/pca9535.hpp)) *new*
- [MCP23x17 IO expander](http://xpcc.io/api/classxpcc_1_1_mcp23x17.html) 
([source](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/gpio/mcp23x17.hpp)) *new*

## I2C and SPI Configuration

The I2c- and SpiMasters will call configuration functions whenever a different one has been given as an argument than the previous one.
This removes the need for the user to manage the configuration 'tag' and allows for simpler configuration functions.

## I2c Device

I2c Drivers have already had a base class called `I2cDevice`, however, now this [new baseclass](http://xpcc.io/api/classxpcc_1_1_i2c_device.html) also holds the Transaction Object and extends the `NestedResumable` class for you.

Now only one transaction object per Driver is allowed by default, so this deprecates the `I2cTagAdapter` Wrapper class. However, it is allowed to use a custom I2cTransaction class as is done by the [SSD1306 driver](https://github.com/roboterclubaachen/xpcc/blob/develop/src/xpcc/driver/display/ssd1306.hpp#L116) for example.

The new I2cDevice class allows for a significant verbosity in typical transaction setup code, with methods that configure and start the transaction object in one line.
It also provides a default `ping()` method directly from the base class and allows to set a new device address after instantiation.

## Resumable Functions

The stackless Coroutine classes have been renamed to [Resumables](http://xpcc.io/api/group__resumable.html) since this is a much better description of their purpose.

Also checkout this cool new proposal on adding resumable functions to C++17: [N4134](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4134.pdf).


## XPCC (the protocol)

- IOStream overloads for all Packets are now automatically generated. This makes stringifying the packet a lot simpler.
- Caller Tasks can now also be called as resumable function.
- Postman now enforces type-safety of return type on Resumable Actions
- Enums can now have underlying types larger than 8 bit