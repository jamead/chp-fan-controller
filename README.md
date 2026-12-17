# EIC CHP Fan Controller

The EIC Common Hardware Platform (CHP) Fan Controller is a six-channel fan control and monitoring board designed at Brookhaven National Laboratory for the Electron-Ion Collider (EIC). The board uses six TI AMC6821 controllers to independently regulate the speed of 12 V, four-wire PWM fans and monitor their rotational speed through tachometer feedback. Two onboard Bosch BMI323 six-axis IMUs provide vibration sensing for monitoring fan and chassis mechanical health. All fan controllers and vibration sensors are accessible through a shared I²C interface.

![EIC CHP Fan Controller PCB](fan_controller.png)

## Key Features

- Six independent 12 V PWM fan channels with tachometer feedback
- Individual fan fault indication LEDs
- Two Bosch BMI323 accelerometer/gyroscope sensors for vibration monitoring
- Shared I²C interface with individually addressable fan controllers
- 12 V and 3.3 V supply inputs with power status LEDs
