# Hour Glass Kit firmware


[My Youtube video of this process](https://youtu.be/uuZZEVhCWIg)

This is a C program written for driving the 57 led hourglass kits available on sites like Banggood, ICStation, Ebay etc. The kit uses a STC15W201S mcu. I noticed this chip and other STC chips were in a lot of the cheap kits being sold. It is an 8051 based mcu in a 16 pin package. The 8051 was an Intel mcu that was popular back in the 80s and 90s. If you were a reader of the Circuit Cellar Ink back then, you read about a lot of projects based on this chip. I used what I learned from the magazine to build an 8031 based system on a breadboard and program it with a homemade eprom programmer. So mostly out of nostalgia, I bought some of these kits and some extra chips and started programming.

 The program was compiled using the SDCC compiler. The mcu has 1K of program memory, 256 bytes of ram, and 4K of eeprom. It is cheap and available from LCSC. The only hardware required to program the STC mcu is a USB to TTL serial converter like the CH340. STC-ISP is the free utility used to download the program and data to the STC. The new firmware allows you to display your own patterns. It cycles through each page. The pushbutton is used to adjust the speed it cycles. I have written a P5 JS program that can create the data for the display in the Intel hex format. The Javascript program can generate an Intel hex file that can be read by the STC-ISP software. The data is stored in the mcu eeprom. Each page or screen of data is stored in 12 bytes. The first 2 data bytes of the hex file are the number of pages. The maximum number of pages is 341 for the 4k eeprom STC15W201S.

There are 2 Intel hex files. The HG_eep2_bin.hex is the firmware. The page_336b.hex is a sample data file that can be programmed into the eeprom. You can also load the data file into the led editor. It contains 336 pages of data. The C source file contains the Windows batch file I used to compile the program. I stored the 2 source files in the same folder that I put the SDCC compiler in. This is kind of messy but it made things simpler.

## Warning!!!!!!!!!!!!!
  There is no way to read the original firmware that's in the chip so you can't revert back to it. If you want to keep the original operation of the kit, you should put the original chip aside and buy new blank chips for experimenting. They are cheap from LCSC. At this time they are less than 35 cents in USD if you buy 10. You can also get the STC15W204S which has 4K of program memory but only 1K of eeprom. The firmware will run on either chip but the 1K of memory limits the number of pages to 85. If you want to experiment with these chips and the SDCC compiler, I would get some of the STC15W204S chips. My firmware takes most of the 201S chips program memory so more complex programs would quickly eat up the 1K. The STC15W204S can also be programmed with the free trial version Keil IDE. This is a very nice IDE with a simulator. Most of the samples in the STC datasheet use this flavor of C . Keil has a 2K limit so you can only use half the program memory of the 204S. The 2k limit is also a lower limit and the 1K 201S chip is not supported.


You can download the STC ISP programming software from  [here](http://www.stcmicro.com/rjxz.html).
![](https://github.com/Rick-100/silver-goggles/blob/main/Images/STC-ISP.png)


It's an RAR file and I used 7Zip to unzip it. It unzips to a single  exe file that doesn't have to be installed. I just moved it to a utilities folder.

 The circuit doesn't take much power since only one led is lit at a time, so it can be powered by the USB converter. The program circuit is pretty simple.  It's just a switch in the ground line and a 220 Ohm resistor on the USB converter TX line. To program the chip, wire the USB converter to the 4 pin header like the schematic below. Plug in the converter and determine what Com port it's on. Run the STC-ISP software by clicking the exe file.  Windows will ask permission to run the file so say yes. The program pops up a garbled message about eeprom so just click OK and it will run. Select your Com port, the STC15W201S mcu, and a 24 MHz clock speed. Use the Open Code File and Open EEPROM File buttons to load your code and data. Then click the Download Program button. Now turn the power off and back on for the mcu by opening and closing the switch in the ground connection between the kit and the USB converter. The download process should start and finish pretty quickly. The new firmware should start running immediately and cycling through the pages. You will notice some of the leds are dimly lit when they should be off. This is caused by the TX and RX lines being connected and interacting with the circuit. Unplug them and it should work as expected.
 I had problems downloading to the chip when I used a cheap push button switch. It produced a lot of failed downloads. That's why I use a lever type microswitch. The datasheet shows a different download circuit with a diode on IO pin the and the power switch on the positive line. I'm sure it works but I didn't have the diode so I saw this method somewhere online.

[SDCC Compiler](https://sourceforge.net/projects/sdcc/files/)

[English Datasheet](http://www.stcmcu.com/datasheet/stc/STC-AD-PDF/STC15-English.pdf)

## Programming Circuit

![](https://github.com/Rick-100/silver-goggles/blob/main/Images/Schematic_HG.png)


The led pattern editor is written in P5 JS. This is kind of like Javascript with training wheels that uses some libraries to make things simplier. I started out writing the program in Visual Basic 6 of all things. I was familiar with VB6 and it produces exe files. Then I ran across some youtube videos about P5 JS. Since most people don't like downloading exe files and P5 JS runs in the browser, I thought it might be more comfortable for other people to use and it wouldn't be limited to windows users. This is my first Javascript program and I'm sure it shows. The program has some basic editing features. You can generate the Intel hex files that the STC-ISP programming software can read. It doesn't have a save function but you can copy the hex file text in the text window and then paste it into an empty txt file. The led editor can read the file you just created so you can save and load your work. If you load a file with the append checkbox checked the file will be tacked on to the pages you have already created. The insert button inserts one empty page at the current position. The delete button deletes the current page. There is a slider for quickly navigating through the pages and the < and > buttons do one page at a time. The Play button lets you cycle through the pages to see what the animation looks like. The second slider is the speed of animation.

[My P5 JS Led Editor](https://rick-100.github.io/STC-Hourglass-Led-Editor-P5-JS/)

![](https://github.com/Rick-100/silver-goggles/blob/main/Images/LED%20EDIT%20screenshot%202020-10-01%20211112.png)

## Kit Schematic

![](https://github.com/Rick-100/silver-goggles/blob/main/Images/Hourglass%20Shaped%20LED%20Flashing%20Light%20Circuit.jpg)

## Assembled kit

![](https://github.com/Rick-100/silver-goggles/blob/main/Images/Hourglass_assembled.png)



