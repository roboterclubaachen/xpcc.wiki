Some examples that should be available on almost every platform.
Add any examples that you find missing!

Also we should sometime in the future create a table that show which examples are avialable for which devices/devboard at the moment.

## adc/basic
* read value from one pin and write to logger
* something like _stm32f3_discovery/adc/simple/_

## adc/continuous
* show how adc works in free running mode
* something like _stm32f3_discovery/adc/continous/_

## adc/interrupt
* show how adc works using interrupts
* something like _stm32f3_discovery/adc/interrupt/_

## blink
* blink some leds on devboard using xpcc::delay_ms
* _stm32f0_discovery/blink/_ without the clock out code

## can
* show how to use can driver without xpcc communication
* something like _avr/can/mcp2515/_

## display
* show how you can use gpio or fsmc with xpcc to drive graphic displays
* like _lpcxpresso/lpc11c24/display/s75/_

## exti
* show how to use external interrupts
* something like _stm32f4_discovery/exti/_

## i2c
* use i2c to talk to xpcc supported device
* for stm32 discovery boards drivers for on board chips would be great
* like _avr/i2c_

## timeout
* show how to use xpcc::Timeout<>
* like _avr/timeout_

## timer/basic
* start timer
* delay_ms
* read back counter and write value to logger

## timer/capture
* maybe generate pwm on one channel
* capture on other channel (user must connect pins)
* write something to logger

## timer/encoder
* for stm32 only

## timer/interrupt
* setup overflow interrupt
* print message to logger in interrupt

## timer/pwm
* show how to setup timer to output pwm
* maybe fade led in loop

## uart/basic
* show how to use writeBlocking and how to setup uart
* include reference to uart/logger example as the preferred way to print strings
* _stm32f0_discovery/uart/basic/_ (not quite perfect yet)

## uart/buffered
* show how buffered uart works
* point out influence of buffer sizes
* _stm32f0_discovery/uart/buffered/_ (not at all done)

## uart/logger
* show how xpcc logger works together with uart peripheral
* _stm32f0_discovery/uart/logger/_



