## What is this about

If you're curious about the thought process behind this build, the design choices I made and the challenges I've come across while working on this project, I invite you to read further.

You'll find info about:
* 🔗 **[Hardware](#hardware)**
* 🔗 **[Software](#software)**

## Hardware

#### Arduinos

There are two Arduinos powering the system. They communicate using the IC2 protocol.
The "slave" is connected to and **SDCard Module** which stores song files.
The rest of the components are connected to the "master".

#### LCD

I used quite a lot of components, so at one point I was lacking enough pins on the main board.
The solution I came up with was to connect the LCD using the **74HC595 Shift Register**. To operate
the LCD I used a modified version of the [Liquid Crystal](https://github.com/matmunk/LiquidCrystal_74HC595) library.

#### LED Matrix

This is the central piece of the project. It is operated using the **Matrix Driver**. 
On `pin 17` I connected a **100.000k Ohm** resistor.

#### Joystick

This is used to navigate the menu, change settings and start the actual game.

#### Button Group

I used **4 buttons** for the game itself. Each one corresponds to one of the 4 columns on the matrix.

#### Speaker & Potentiometer

To play sounds in the menu and for the in-game songs, I used a big speaker. I had a more complicated plan
initially, which required a proper speaker. It failed, but I saw the speaker worked well and it was easy
to use, so I kept it down the line. Initially, I connected it to power using a `1k Ohms` resistor but decided
to use a **potentiometer** in the end, to be able to adjust the volume.

#### What didn't work

I initially planned on building a closer replica to OSU. To use an mp3 player to play the songs and use the 
corresponding OSU! Mania 4k file to play the game. I struggled a lot to get the mp3 player to work with the
other components. There was a constant buzzing noise I could not get rid of. From my research, I concluded
that the Arduino doesn't have enough power for Display, Matrix & MP3 player. I thought about it some more
when I got the idea of using another Arduino for the extra components, but the rand into issues on the software
side and dropped the idea altogether. 

## Software

## File format on the SDCard

