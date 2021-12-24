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
when I got the idea of using another Arduino for the extra components, but then ran into issues on the software
side and dropped the idea altogether. 

## Software

The code is split into multiple header files containing classes, generation functions, or globals;
Individual components which provided input have their dedicated class that only exposes the necessary
functionality (Button, Button Grop, Joystick);

#### MasterClass

This one hides the logic for almost everything but the game. That includes the LCD start animation, all the,
menu logic, saving and loading data from EEPROM, settings and high score logic.

There are a few main functions, which when orchestrated make the menu work.
`switchMenu` handles joystick button presses and changes the menu accordingly. It's basically
a big if / switch statement which dictates where you'll go next from a state once the button is pressed;
`updateCursor` handles joystick axis input and moves the cursor accordingly. If I hold up, I move up.
 If I hold down I move down.
`showMenuSections` shows a paginated view of the current section. A right arrow indicated the item I'm 
on right now, and up & down arrows on the right let you know if you can go up and down. The pagination logic
is a bit tricky. If you stay on the same page while moving up & down, the page will not scroll. But if a move
would take the cursor out of the page, the page is scrolled in the corresponding direction to account for the change.

The menu contains the **Settings** section where you can control:
* Player Name: Based on a system similar to the one which I implemented in a past homework. You've got a fixed number
  of letters to work with (6 in this case). you can move left / right to change which position to modify and 
  up / down to change the actual letter. Symbols cycle [a-zA-Z<space>-a...].
* difficulty, MatBrightness, Contrast: All use the same function which basically draws a horizontal slider, the
  amount of which maps to the corresponding settings range. This function is cool because it accepts another function
  as the parameter which is meant to update the corresponding setting. For example to display the contrast subsection
  and update it in case it changes, I just call `sliderMenu(settings.contrast, MAX_CONTRAST_BLOCK_COUNT, &setContrast);`
* high score reset: just resets a local buffer containing the high score values and names and updates the EEPROM

The highscore section contains top three scores obtained by playing the game. Whenever a game ends the score obtained
is compared to the others. If there is a change the local buffer is updated, the eeprom is updated and the corresponding
menu section is updated to match the new values.

## File format on the SDCard

