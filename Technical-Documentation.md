## What is this about

If you're curious about the thought process behind this build, the design choices I made and the challenges I've come across while working on this project, I invite you to read further.

You'll find info about:
* 🔗 **[Hardware](#hardware)**
* 🔗 **[Software](#software)**
* 🔗 **[Song structure](#file-format-on-the-sdcard)**
* 🔗 **[Challenges](#challenges)**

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

#### Game

The game class handles everything related to the game. There are two main modes you can play the game.

In `Survival` (which is the POC of the game basically) there are randomly falling pieces and you are rewarded for hitting
the button corresponding to the column the piece is falling on right when it reaches the bottom. When hitting at least a button
a sound is played, base on which combination of buttons you pressed It works by randomly, but according to some fine-tuned
coefficients, generating a new row on the matrix (at the top) and then scrolling everything down. At each step the button
states are updated. At a fixed interval we check for hits & misses and update the score and lives accordingly. The difficulty
increases as time passes (more pieces appear, lives recover harder and are lost more easily). In the end, you lose when you're 
out of lives.

In `Song Mode`, you start by picking a song. This is similar to `Survival`, with a few key differences. The bars don't appear 
randomly, but are based on a song and follow its rhythm. There and **4 songs** in total. Their details are stored on an SDcard.
The *slave* sends buffers of data (containing at most 7 notes and their durations) to the *master*. The master then interprets them
and generates the map accordingly. The game plays the same as in survival: you have to hit the falling bars. The cool difference is
that if you hit the targets, you'll hear the corresponding sound, thus reproducing the entire melody if you play correctly. The 
selected difficulty affects the tempo of the song, how fast you lost life for mistakes and how much life you get back for correct hits.

## File format on the SDCard

The files stored on the sd card have a very simple format. Each note is described by a pair of integers on a line. The first describes 
the note (frequency, or whatever it is that which we give to the tone function). The second one describes the **duration divider** which 
tells you if it's a full note, a quarter, a pause, etc. Using tempo we can find the duration of the full note, which we can divide to find 
the duration of every other note and thus how long the falling bar corresponding to it will be. Negative dividers mark a dotted note (they make the duration 1.5 times longer). This structure, as well as the songs, are inspired by [Arduino Songs](https://dragaosemchama.com/en/2019/02/songs-for-arduino/).

ex:  
659 16 // ->  E5 with duration of 1/16 * whole note  
494 8 // -> B4 with duration of 1/8 * whole note  
494 -8 // -> B4 with duration of 1/8 * 3/2 * whole note  

## Challenges

There were a few pieces of code to which I dedicated quite a bit of thinking, but those were not the main issues. The platform is very
restrictive having only 2Kb of SRAM. I had to come up with questionable coding style decisions, sacrificing performance (although, in a non-noticeable manner) and playing around allocation and deallocation of memory in order to have **enough** so everything keeps working. For example, I created a function that loads (basically regenerates it) the current menu section thus using memory only for one instead of 5 of them. I used code blocks to force faster deallocation of memory, as well as many other optimizations. Despite this, while running, I'm probably (intuitively from the way it behaved before and after a few minor changes) using 95%+ of the memory. 

Aside from those, I lost a lot of time brainstorming and failing to make the hardware work. But that is to be expected when tackling an ambitious project.
