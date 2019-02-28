# Introduction

This project makes use of a simple GPS module and LCD screen to display real time latitude and longitude data.  A link to a demonstration is below.

https://www.youtube.com/watch?v=hd1Xk_ka1Hs

# Parts

Parts used for this project are listed below.  The exact GPS module is not crucial as long as the chosen module has RX and TX ports that use TTL.

- ELEGOO UNO R3

- BEITIAN BN-280 GPS RECEIVER

- ELEGOO POWER DISTRIBUTION BOARD

- LCD 1602 MODULE

# Description

Determining GPS location is easier than ever with all of the cheap modules on the marketplace.  There are plenty of existing libraries for many microcontrollers that allow for quick and easy access to information from the GPS module.  The standard output from GPS modules is the National Marine Electronics Association (NMEA) protocol.  This output is a string of information that read out serially every time the GPS receiver updates.  This protocol is readable but it is very hard to interpret rapidly.  To better handle the data, either a custom script can be used or an existing library can be used.  This project makes use of the TinyGPS++ library which is easy to set up and comes with great examples to get started.