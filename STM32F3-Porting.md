= STM32F3 Porting =
This page aims to document the effort of porting XPCC to the new STM32F3 series.

== Complete and Tested ==
* None (_we do not have any hw for testing at the moment_)

== Software Complete ==
* GPIO
* CAN
* UART (_might still need a fix to stm32f3 lib_)
* Clock and Power

== Being worked on ==
* Comparator [ekiwi]

== To Do ==
* Timer (_while all new features are implemented in regs in a backwards compatible way, the port mapping needs to be checked_)
* Opamps (_not high priority, if you need this feature we would appreciate any help we can get in bringing this to XPCC_)