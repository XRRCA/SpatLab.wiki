_We don't cover the basics of programming here in this wiki, but if you want a quick and thorough introduction into programming (specifically C languages) you can check out the [unity-scripting](https://github.com/XRRCA/unity-scripting) repo which has a basic introduction in the **README.md**._

_For other resources more targeted towards **visually orientated creative coding**, check out the [Creative Coding Repo](https://github.com/XRRCA/CreativeCoding)._

# Visual vs Written Programming

In the context of creative coding, visual scripting and written scripting languages offer different approaches to programming and expressing ideas. Let's explore the differences between the two:

## Example of a 200Hz sine wave oscillator with 0 phase and 0.5 amplitude

| ![Example of sine wave oscillator in PlugData (Pd)](resources/Creative-Coding/plugData.png) | ![Example of sine wave oscillator in SuperCollider (sc)](resources/Creative-Coding/superCollider.png) |
| :-: | :-: |
| PlugData (Pd) | SuperCollider (sc) |

## Visual Scripting

Visual scripting involves using a graphical user interface (GUI) to create programs by connecting pre-built nodes or blocks together. Each node represents a specific action or function, and the connections between nodes determine the flow of the program. Here are a few characteristics of visual scripting:

- Graphical Representation: Visual scripting provides a visual representation of the program's structure, making it easier for non-programmers or beginners to understand and work with.
- Drag-and-Drop Interface: Users can drag and drop nodes onto a canvas and connect them using lines or arrows to define the flow of the program.
- Node-Based Logic: Each node represents a specific operation or function, such as mathematical calculations, conditional statements, or data manipulation.

Visual scripting is often favored by artists, designers, and non-technical individuals as it allows them to express ideas visually and create interactive experiences without delving into traditional textual programming.

Pure Data (Pd) and Max/MSP are both visual programming languages used for creating and manipulating real-time audio and multimedia. They allow you to create interactive, real-time audio and visual performances, as well as interactive installations, multimedia applications, and more.

### Pure Data

Often abbreviated as Pd, Pure Data is a free and open-source graphical programming language for audio and multimedia. It was created by Miller Puckette in the 1990s as a follow-up to his earlier programming language, Max. Pd is designed to be highly extensible and flexible, and it can be used for a wide range of audio and multimedia applications.

There's a a few 'nicer' distributions of Pd available. A good one is called [PlugData](https://plugdata.org/), which you can use standalone or as a plugin in your DAW of choice. It also contains libraries such as [Cyclone](https://github.com/porres/pd-cyclone) which contains many clones of Max MSP objects.

### Max/MSP

Max/MSP, on the other hand, is a commercial visual programming language for music and multimedia developed by Cycling '74. Max/MSP has been around since the 1980s and has since been used in many different fields, including music, art, performance, and education. Max/MSP is known for its user-friendly interface and powerful tools for working with audio, video, and other multimedia.

Inside Ableton Live Suite 11 you also have Max4Live (M4L), which contains a packaged version of Max/MSP which you can use to create custom instruments, audio effects, and midi effects.

There is a cheaper license which is available with an educational email with `.ac.` such as: `blahblah@youruniveristy.ac.uk`.

Both Pure Data and Max/MSP are popular among musicians, artists, and designers for their ability to create custom audio and multimedia applications without requiring extensive programming knowledge.

## Written Scripting Languages

Written scripting languages, also known as text-based programming languages, involve writing code using a textual representation. These languages typically have a specific syntax and grammar that need to be followed. Here are a few characteristics of written scripting languages:

- Textual Representation: Programs are written using text-based code, which requires understanding the language's syntax and structure.
- Flexibility and Expressiveness: Written scripting languages offer greater flexibility and expressiveness, allowing developers to create complex algorithms and handle intricate logic.

Written scripting languages provide a more traditional programming approach and are often favored by experienced programmers or those who require more fine-grained control over their code. They offer a wider range of libraries, frameworks, and tools, enabling developers to create highly customized and optimized solutions. In audio contexts text-based programming is often associated with _live coding_.

Live coding for audio is a performance practice where musicians and artists create and manipulate sound in real-time using programming languages or specialized software. It combines the elements of live performance, improvisation, and coding to create immersive and interactive audio experiences.

_[gibber](https://gibber.cc/playground/index.html) is a fun web browser ide for playing with live coding audio-visual content_

### SuperCollider

[SuperCollider](https://supercollider.github.io/) is a powerful and versatile free open-source programming language and environment specifically designed for audio synthesis, composition, and performance. It provides a platform for real-time audio processing and algorithmic music creation. With the [Ambisonic ToolKit](https://www.ambisonictoolkit.net/download/supercollider/) (ATK) plugin suite you can perform vector based amplitude panning in real time.

Both visual scripting and written scripting languages have their own strengths and weaknesses. Visual scripting excels in simplicity, accessibility, and quick prototyping, while written scripting languages offer more control, flexibility, and advanced functionality. The choice between the two depends on the specific needs and skill sets of the individual or team working on the creative coding project.

## Embedded Systems (Bela, Daisy, Teensy, Arduinoetc...)

An embedded system is a microprocessor-based computer hardware system with software that is designed to perform a dedicated function, either as an independent system or as a part of a large system. At the core is an integrated circuit designed to carry out computation for real-time operations.

You are probably familiar with Arduino microcontrollers, commonly used with sensors to create interactive artworks. However there are systems are better orientated to deal with audio running at low latency.
Latency is the delay between an action and a result. When working in real-time audio processing and performance, this delay can make a difference in how the work is being percieved. You can read more about [Digital Signal Processing (DSP) here](Digital-Audio-Basics)

As of 2023 there are two main embedded systems which we provide support for at RCA, which is the Bela, and the Daisy Seed.

## Resources
+ 
