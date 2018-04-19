# DAQ system for Schottky resonator at CSRe

One of the project for the Schottky resonator at Experimental Cooler Storage Ring (CSRe), Lanzhou, is the decay observation of the *long life-time* nuclide. 

The special demand of this DAQ system:
* successively collecting both large size and amount of data

## Hardware of the system

![image](https://github.com/SchottkySpectroscopyIMP/data-acquisition/blob/master/wiki-pic/DAQ-Hardware.png)

The whole system is based on a `spectrum analyzer` (R&S FSVR7), an `IQ recorder` (R&S IQR100), an independent `trigger system` and the `server`.

* [`spectrum analyzer`](https://www.rohde-schwarz.com/us/product/fsvr-productstartpage_63493-11047.html): digitizes the analog signal from the resonator, and filters it to the frequency range of interest
* [`IQ recorder`](https://www.rohde-schwarz.com/us/product/iqr-productstartpage_63493-11213.html): packs the data flow into files and exports them to the server
* [`trigger system`](https://github.com/SchottkySpectroscopyIMP/ArduinoTriggerSystem): catch the trigger signal and sends a *triggered* message to the server
* `server`: control the whole system and stores the data files

## Software of the system 

The software has two version, command-line interface (CLI) and graphical user interface (GUI).

### version 1. CLI

The first version was used in the beamtime of Dec. 2016 and Dec. 2017.

The interface:
![image](https://github.com/SchottkySpectroscopyIMP/data-acquisition/blob/master/wiki-pic/DAQ-Software_CLI.png)

The flow of the process:
![image](https://github.com/SchottkySpectroscopyIMP/data-acquisition/blob/master/wiki-pic/DAQ-Software_CLI_flow.png)

[`code`](https://github.com/SchottkySpectroscopyIMP/data-acquisition/tree/cli-continuous)

### version 2. GUI

The second version has been used from the beamtime of Jan. 2018 until now.

The interface:
![image](https://github.com/SchottkySpectroscopyIMP/data-acquisition/blob/master/wiki-pic/DAQ-Software_GUI.png)

The flow of the process:
![image](https://github.com/SchottkySpectroscopyIMP/data-acquisition/blob/master/wiki-pic/DAQ-Software_GUI_flow.png)

[`code`](https://github.com/SchottkySpectroscopyIMP/data-acquisition)