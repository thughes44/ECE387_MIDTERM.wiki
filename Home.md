# Introduction

This project makes use of a simple GPS module and LCD screen to display real time latitude and longitude data.  A link to a demonstration is below.

https://www.youtube.com/watch?v=hd1Xk_ka1Hs

Here is another link to a folder full of pictures and a short presentation on GPS modules

https://drive.google.com/open?id=1LuuNtoZc-LLYG1wqKTmnh_pZ5F5g1DGe

# Parts

Parts used for this project are listed below.  The exact GPS module is not crucial as long as the chosen module has RX and TX ports that use TTL.

- ELEGOO UNO R3

- BEITIAN BN-280 GPS RECEIVER

- ELEGOO POWER DISTRIBUTION BOARD

- LCD 1602 MODULE

# Description

Determining GPS location is easier than ever with all of the cheap modules on the marketplace.  There are plenty of existing libraries for many microcontrollers that allow for quick and easy access to information from the GPS module.  The standard output from GPS modules is the National Marine Electronics Association (NMEA) protocol.  This output is a string of information that read out serially every time the GPS receiver updates.  This protocol is readable but it is very hard to interpret rapidly.  To better handle the data, either a custom script can be used or an existing library can be used.  This project makes use of the TinyGPS++ library which is easy to set up and comes with great examples to get started.  The TinyGPS++ library is for use on the Arduino UNO and is purposely written to use as little device memory as possible.  Interacting with the 16x2 screen is simple with the Arduino is relatively simple as there is also a library for this as well.  Getting the connections to the screen correct is the most challenging part of using the LCD.  Once connected, information can be pushed to the screen for display.  TinyGPS++ includes functions to pull specific information out of the NMEA string.  These functions are used to grab the latitude and longitude and push it to the LCD screen.

# Code Explanation

GPS modules make use of serial communication which means the Arduino must be setup to receive this data.  The Arduino UNO normally only allows for serial communication on pins 1 and 2.  Other pins can be used if the Software Serial library is used.  This library is included with the Arduino IDE and is how the GPS data is read into the microcontroller.  The top of the code shows the necessary libraries that are included.  Software Serial along with TinyGPS++ and Liquid Crystal are the three necessary libraries for this project.  Pins are then defined for both the screen and gps modules which allows for objects to be instantiated.  The setup is straightforward, the screen is initialized and information for the TinyGPS++ library is printed to the serial monitor.  After setup, the loop continuously calls the function displayInfo(), which is what prints the GPS information to both the serial monitor and the screen.  The if statements in this function insure that the data coming from the GPS module is good before it prints to the outputs.