* All tests are run using the SampleDrawTime class.
* The test is designed to be ***much*** more intensive than any normal use of VTerminal, so the results are at the worst end of the spectrum.
* The "Total Measurements" value will vary from test-to-test as the final result deletes the lowest, and highest, 10% of measurements for a more accurate result.

If you would like to have your test results listed here, then open an issue with your results and system specs.

## Ubuntu 16.04.3 LTS

### Specs & Notes

* CPU: Intel(R) Core(TM) i5-3570k CPU @ 3.40GHz
* RAM: 16GB DDR3
* Graphics: Xeon E3-1200 v2/3rd Gen Core processor Graphics Controller
* Run with version 3.0.0-BETA

### Windowed Mode Results

    Avg Draw Time: 2.603860 ms
    Avg FPS: 384.045196
    Total Measurements: 5717
    Cached Images: 9720

### Full Screen Mode Results

    Avg Draw Time: 5.382944 ms
    Avg FPS: 185.771933
    Total Measurements: 5958
    Cached Images: 9720

## Windows 10 x64 Professional Edition

### Specs & Notes

* CPU: Intel(R) Core(TM) i7-4790k CPU @ 4.00GHz 4.00GHz
* RAM: 16GB DDR3
* Graphics: NVIDIA GeForce GTX 970
* Run with version 2.20.1-BETA

### Windowed Mode Results
    Avg Draw Time: 3.530253 ms
    Avg FPS: 283.265830
    Total Measurements: 6260
    Cached Images: 9720

## Raspbian on Raspberry Pi 3 B

### Specs & Notes

* CPU: Quad Cortex A53 @ 1.2GHz
* RAM: 864MB
* Graphics RAM: 160MB
* Graphics: 400MHz VideoCore IV
* Run with version 2.9.3-BETA
* VTerminal *could* be used on the Pi3, but only for games where redraws happen every half-second or-so.

### Windowed Mode Results

    Avg Draw Time: 205.481751 ms
    Avg FPS: 4.866612
    Total Measurements: 9981
    Cached Images: 9720