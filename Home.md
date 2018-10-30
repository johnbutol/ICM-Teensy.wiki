Welcome to the ICM-Teensy wiki!

# Project diagram

<pre><code>
|------------|        |------------|        |------------|        <b>|------------|</b>        |------------|
|(1)         |  USB   |(2)         | CANBUS |(3)         | <a href="https://github.com/johnbutol/CCM-busmaster/wiki/Ribbon-cable" title="ICM-Teensy">RIBBON</a> <b>|(4)         |</b>  USB   |(5)         |
|    <a href="https://github.com/johnbutol/CCM-busmaster" title="CCM-busmaster">PC (CCM</a> | -----> | USB TO CAN | -----> |    ICM     | -----> <b>|   TEENSY   |</b> -----> | PI ZERO W  |
| <a href="https://github.com/johnbutol/CCM-busmaster" title="CCM-busmaster">EMULATION)</a> |        | ADAPTER    |        |            | <a href="https://github.com/johnbutol/CCM-busmaster/wiki/Ribbon-cable" title="ICM-Teensy">CABLE</a>  <b>|    3.1     |</b>        |            |
|            |        |            |        |            |        <b>|            |</b>        |            |
--------------        --------------        --------------        <b>--------------</b>        --------------
</pre>