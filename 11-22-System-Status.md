11/22
At a point where the system is generally working nicely.
I have noticed that every so often on weather resync, it the system appears to crash. The year 2022 is pushed onto the 2nd row.
It probably has soemthing to do with overflow of rows/columns on LCD and writing to it when weather description gets too long will cause this issue every so often.

steps to reproduce:
    turn on clock and run
planned debugging/fix steps: 
    *** before crashing 
    -connect serial usb cable
    -verify no components or tasks having issues while running, this was ok before, and not expecting any issues
    -log weather_resync response and lcd commands at runtime after every resync
    -increase weather_resync period
    If no issues are seen here, this means that issue is not with weather_resync mechanism

    *** upon crashing
    log ESP32 stack trace


    *** to force crash
    control weather description string being written, starting from length 1 to ... increment until crash, if no issues, length does not matter
     .......


