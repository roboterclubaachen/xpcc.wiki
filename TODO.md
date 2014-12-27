## Quick and dirty ToDo list 

See the [xpcc 3.0 TODO list as well.](https://github.com/roboterclubaachen/xpcc/wiki/xpcc-3.0)

Goal for XPCC NextGen:

- separate GPIO configure method instead of abusing setOutput and setInput **[done for AVR, STM32]**.
- GPIO Port templates using startPin and Width with assert **[done for AVR8]**.
- GPIO add mask and pin constexpr for all pins **[done for AVR, STM32]**.
- generate Linkerscripts per Jinja2 template as well (for ARM targets only)
- global parameters similar to driver parameters
- replace all resetInterruptFlag with acknowledgeInterruptFlag **[done]**
- move all xpcc/examples into xpcc/tests and write **actual** e-x-a-m-p-l-e-s
- implement new SpiMaster interface and rewrite the drivers for it (like I2cMaster) **[done]**
- Refactor display drivers to remove PORT drivers and replace with DataBus drivers
- Talk about common ADC interface (sometime soon...)
- rename driver xmls from the driver_folder_name.xml to to driver.xml **[done]**
- improve parameter system:
    - parameters without `instances` are global, i.e. driver specific
    - parameters with `instances` exist once per instance
    - users can override parameters through a `parameters` section in `project.cfg`
- remove *architecture* tag in project.cfg as it is redundant now with DeviceIdentifier 
  **[[done](https://github.com/roboterclubaachen/xpcc/commit/0d841b112aaaf1f002d715cb87383acdf8035501)]**

Nice to have for XPCC NG:

- test feasibility of Doxygen group for platforms
- a tool to show local support for platform (scons show_device or something)
- Find a way to only have the project.cfg file, the SConstruct file is kinda redundant
- add build counter to scons tools (increase by one every time project is build, add to defines given to project files with `-D` option)