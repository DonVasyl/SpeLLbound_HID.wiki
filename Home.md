## Welcome to the Spellbound_HID wiki!

![Spellbound prototype interface.](https://github.com/DonVasyl/Spellbound_HID/raw/pictures/pictures/interface.png)

This project maintains HID firmware for ATmega32U4-based boards with Arduino boot loader,
which makes possible using original "retro" game controllers (or it's technically accurate clones) with modern computer systems - those with USB interfaces and Human Interface Device support.

Supported controllers:
* Amiga CD32: SHIFT/CLK/DATA/D-Pad
* * both in extended parallel/serial mode and as a simple 2-button digital joystick
* Atari 7800: Red(Fire1)/Blue(Fire2)/D-Pad
* * this includes all 1- or 2-button digital joysticks with female DE-9 plug
* Micro Genius/Dendy/Pegasus: CLK/STROBE/D0, A/B/SELECT/START/D-Pad
* * yes, should also work with detached Famicom controllers
* Sega MegaDrive: SELECT, A/B/C/START/D-Pad
* * +5V power connection must be rearranged with a switch
* * original MasterSystem controller works
