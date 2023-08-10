# Embedded Systems

![Alt text](resources/Embedded-Audio-Systems/bela-instrument.jpg)

An embedded system is a microprocessor-based computer hardware system with software that is designed to perform a dedicated function, either as an independent system or as a part of a large system. At the core is an integrated circuit designed to carry out computation for real-time operations.

You are probably familiar with Arduino microcontrollers, commonly used with sensors to create interactive artworks. However there are systems are better orientated to deal with audio running at low latency.
Latency is the delay between an action and a result. When working in real-time audio processing and performance, this delay can make a difference in how the work is being percieved. You can read more about [Digital Signal Processing (DSP) here](Digital-Audio-Basics)

Embedded audio systems can be pretty useful for exhibiting work as it tends to have a smaller more condensed footprint which saves you requiring an computer, audio interface, amps, etc.

As of 2023 there are two main embedded systems which we provide support for at RCA, which is the Bela, and the Daisy Seed. But similar things can be achieved with Teensy, Raspberry Pi, ESP32, etc...again.

## Example of a 440Hz (A4 note) sine wave oscillator in C++

| ![Alt text](resources/Embedded-Audio-Systems/bela-example.png) | ![Alt text](resources/Embedded-Audio-Systems/daisy-example.png) |
| :-: | :-: |
| Bela | Daisy Seed |

When it comes to programming in C++, the function which creates a sine wave oscillator is far more abstracted in the DaisySP library, than in the Bela example, which may be appealing to someone who is knew to C++ or other C-like languages.
For beginneers, they both have compilers which allow you to create embedded systems using PureData patches which are much simpler to program.

## Bela



## Daisy Seed

