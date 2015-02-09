Welcome to the SolderingIron wiki!

Here we will document all things how to build an own SolderingIron.
If s.th. is unclear or missing please create an [Issue](https://github.com/debaal/SolderingIron/issues).

# Programming
To program the SolderingIron you will need a programmer. 
We use the open source programmer [usbasp](http://www.fischl.de/usbasp/) by Thomas Fischl.
On the Software side we base on the Linux tool chain.
(If your running an other Operating System you could work from a Live-Image like [KNOPPIX](http://www.knoppix.org/).) 

## Software Setup
TODO
* git
* make
* avrdude

## Initial Setup
The first time programming you have to flash the correct FUSE-Bits to set the CPU-Clock to 8MHz.
Therefore set the Jumper/Switch at your Programmer to Slow programming.
Open a Terminal Window and change the working directory to a place were you want to store the code.
After that run the following commands.

	git clone https://github.com/debaal/SolderingIron.git
	cd Firmware/build/
	make fuses

If a message appears witch asks you that whether you want to change FUSES back - select **no**!
It worked all right if you continue with the next section and no error appears.

## Programming
	make program

If you like to run one of our software tests (eg. test-display.c) you could do so with

	TARGET=tests/test-display make program
