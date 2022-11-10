# Introducing the TA-Regulator

This is an energy diverter that helps **storing excess solar energy in a storage heater (“thermal battery”) or boiler**. This helps to enhance PV self-consumption (the amount of PV energy that is used directly “on the spot”) and allows prosumers to avoid unnecessary energy transfer into the distribution network (which you have to pay for), or in the case of zero-export to increase your PV production.

The TA-regulator uses off-the-shelve hardware components that are easy to find, while it is programmed in open-source Arduino code that runs on a MKR Zero board. The code is modular, making it possible to change or add specific functionality if you are at ease with the Arduino language.

Work on the prototype started in 2020, and during 2021 the regulator was intensively tested and optimised. Since 2022 the TA-Regulator has been put in active use (during the heating season).

Be warned: it is a rather complicated project, and works currently only with Fronius or SunSpec Modbus compatible inverters! If you are not a determined tech-enthusiast, you may be better served with a ready-to-go commercial solution.