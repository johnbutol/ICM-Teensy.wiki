Welcome to the ICM-Teensy wiki!

# Project diagram
```
|------------|        |------------|        |------------|        |------------|        |------------|
|(1)         |  USB   |(2)         | CANBUS |(3)         | RIBBON |(4)         |  USB   |(5)         |
|    PC (CCM | -----> | USB TO CAN | -----> |    ICM     | -----> |   TEENSY   | -----> | PI ZERO W  |
| EMULATION) |        | ADAPTER    |        |            | CABLE  |    3.1     |        |            |
|            |        |            |        |            |        |            |        |            |
--------------        --------------        --------------        --------------        --------------
```