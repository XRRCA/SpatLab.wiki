# Instructions

## Requirements

+ Laptop with **USB-C**
  + _you can use a **USC-C to USB-A adapter**, you will only be able to use the usb peripherals such as audio and speaker interface, midi instruments, keyboard and mice etc. The display and power will not work!_
+ Required drivers which are described below.

## Step 1: Make sure everything is on

Pretty self explanitory but just check that you're turned on all 3 Power distribution units (PDU), and check that the audio interface has got light from the display.
The 3 PDUs power the speakers, audio interface, peripherals, basically everything on the table and in the rack is powered by the 3 PDUs so make sure they're on pls.

_You don't have to turn on the PC if you're using your own laptop but handy to have on to debug and figure out if and why your laptop isn't working._

![Alt text](resources/Using-your-laptop-in-spatlab/pdu-spatlab.gif)

## Step 2: Plug in USB-C Cable

Plug it into your computer, and check it's a slot which accepts power delivery.
Otherwise you can plug in your charger on the extension on the left of the table legs.

![Alt text](resources/Using-your-laptop-in-spatlab/laptop-spatlab.gif)

## Step 3: Check/Change Input Source

Using the controls on the back of monitor, you can change the input to USB-C/HDMI 1

![Alt text](resources/Using-your-laptop-in-spatlab/monitor-controls-spatlab.jpg)

![Alt text](resources/Using-your-laptop-in-spatlab/monitor-screen-spatlab.gif)

## Step 4: Install Required Drivers/Software

To be able to correctly set up the routing of audio from your laptop to the speakers, you'll need the [MOTU Pro Audio Installer](https://motu.com/en-us/download/product/322/?details=true).

You also may need the [GLM Software](https://www.genelec.com/glm) to be able to control the presets and volume of speakers if you don't have the main Spatlab PC on, if you do this you will need to load the correct _.sam_ file as shown below (you will need to download this [zip file](https://github.com/XRRCA/SpatLab/raw/refs/heads/main/SpatLab-Config-Files/Settings%20GLM/Current/GLM_Setup.zip) containing the .sam file + impulse repsonses for the room).

![Alt text](resources/Using-your-laptop-in-spatlab/glm-samfile.png)

## Step 5: Check Audio Settings

You may need to adjust your audio settings for your specific software/operating system

### Windows

![Alt text](resources/Using-your-laptop-in-spatlab/windows-audiocheck.gif)

### MacOS

![Alt text](resources/Using-your-laptop-in-spatlab/mac-audiocheck.gif)

### Reaper

![Alt text](resources/Using-your-laptop-in-spatlab/reaper-audiocheck.gif)
