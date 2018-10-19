Welcome to the ICM-Teensy wiki!

# Project diagram

<pre><code>
|------------|        |------------|        |------------|        <b>|------------|</b>        |------------|
|(1)         |  USB   |(2)         | CANBUS |(3)         | RIBBON <b>|(4)         |</b>  USB   |(5)         |
|    <a href="https://github.com/johnbutol/CCM-busmaster" title="CCM-busmaster">PC (CCM</a> | -----> | USB TO CAN | -----> |    ICM     | -----> <b>|   TEENSY   |</b> -----> | PI ZERO W  |
| <a href="https://github.com/johnbutol/CCM-busmaster" title="CCM-busmaster">EMULATION)</a> |        | ADAPTER    |        |            | CABLE  <b>|    3.1     |</b>        |            |
|            |        |            |        |            |        <b>|            |</b>        |            |
--------------        --------------        --------------        <b>--------------</b>        --------------
</pre>