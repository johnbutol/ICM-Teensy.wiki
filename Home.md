Welcome to the ICM-Teensy wiki!

# Project diagram

<pre><code>
|------------|        |------------|        |------------|        <b>|------------|</b>        |------------|
|(1)         |  USB   |(2)         | CANBUS |(3)         | RIBBON <b>|(4)         |</b>  USB   |(5)         |
|    PC (CCM | -----> | USB TO CAN | -----> |    ICM     | -----> <b>|   TEENSY   |</b> -----> | PI ZERO W  |
| EMULATION) |        | ADAPTER    |        |            | CABLE  <b>|    3.1     |</b>        |            |
|            |        |            |        |            |        <b>|            |</b>        |            |
--------------        --------------        --------------        <b>--------------</b>        --------------
</pre>