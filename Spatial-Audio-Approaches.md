This part of the series deals with the following:

+ Spatial Audio Basics – a short history of practice and concepts in spatial sound and music design. The focus is describing multichannel audio for artists and first-timers. This includes an introduction to terminology such as binaural and Ambisonic sound rendering.
+ ~~Facebook 360 Spatial Workstation – setting up and using the industry standard tool for immersive audio production for 360 video content. (Videos)~~
+ Ambisonics in Reaper – using paid and open source technologies to produce Ambisonic content at home and in the Spatial Audio Lab in White City. (Web page and Videos)
+ Getting your work out there – deeper discussion of multichannel audio for large speaker arrays and how to host your spatial audio on services like YouTube and HOAST360. (Web page and Videos)
+ Locative Sound - using individual sound source to create interactive systems.
+ Realistic acoustics in virtual spaces – using rendering systems to “bake” realistic acoustics into your Unreal and Unity game worlds. (Recorded Workshop)
+ Advanced Spatialisation Approaches – a review of further techniques such as SuperCollider, Spat in Max/MSP. (Recorded Workshop)

# Spatial Audio Basics

Spatial audio refers to a technology and technique that enhances the perception of sound by creating a three-dimensional auditory experience for the listener. Unlike traditional stereo audio, where sounds are usually presented as coming from two distinct channels (left and right speakers), spatial audio attempts to replicate how we perceive sound in the real world, where it can come from any direction around us.

There are many different algorithms and methods for creating spatial audio ([which you can read more about here](https://abbeyroadinstitute.nl/blog/spatial-audio-continuing-evolution/)), but we are going to focus on **Ambisonics** and **Binaural** audio systems.

## Ambisonics

Ambisonics is a surround sound technique that aims to capture and reproduce a three-dimensional audio experience, allowing listeners to perceive sound as if it's coming from all around them. It was developed in the 1970s by Michael Gerzon and Peter Fellgett and has since become a foundational technology in the field of spatial audio.

Key features of Ambisonics include:

1. **Full-Sphere Representation**: Ambisonics goes beyond traditional stereo or even 5.1/7.1 surround sound setups. It captures sound in a spherical manner, allowing for a more immersive and accurate representation of the auditory environment. This includes both horizontal (azimuth) and vertical (elevation) dimensions.

2. **Decoding Flexibility**: One of the strengths of Ambisonics is its decoding flexibility. The encoded audio can be decoded and played back through various speaker configurations, ranging from traditional stereo setups to more complex loudspeaker arrays such as found in SpatLab in RCA White City.

3. **B-Format**: Ambisonics audio is often represented in what's known as B-format. First Order B-format signals consist of four channels: W (omnidirectional), X (front-back), Y (left-right), and Z (up-down). These channels represent different aspects of the sound field and are used for encoding and decoding.


5. **HRTF (Head-Related Transfer Function)**: HRTF is a critical component of spatial audio. It's a set of filters that account for how the shape and position of the listener's ears affect the way sound arrives at each ear. By processing audio through an individual's HRTF, spatial audio systems can create a personalized and accurate 3D audio experience.

6. **Object-Based Audio**: This approach involves encoding audio as objects with positional information and other attributes. These objects are then rendered in real-time based on the listener's position and orientation, allowing for dynamic spatial effects.

7. **Wave Field Synthesis (WFS)**: WFS creates virtual sound sources by using an array of speakers distributed around a listener. By manipulating the timing and amplitude of each speaker's output, WFS can simulate the arrival of sound waves from different directions, creating a convincing 3D audio experience.

Spatial audio is commonly used in various applications, such as:

- **Virtual Reality (VR) and Augmented Reality (AR)**: Spatial audio enhances the sense of immersion in virtual environments by accurately representing the direction and distance of sounds, making the experience more realistic and engaging.

- **Gaming**: Spatial audio in gaming allows players to better locate in-game sounds, which can enhance gameplay and increase situational awareness.

- **Music Production**: Musicians and producers can use spatial audio techniques to create more immersive and dynamic listening experiences for their audiences.

- **Film and Television**: Spatial audio enriches the audiovisual experience by enhancing storytelling, creating a more realistic atmosphere, and increasing emotional engagement.

# Facebook 360 Spatial Workstation

**DEPRECATED on look out for open source 360 video/audio follying tool.**

# Ambisonics in Reaper

Please see the Moodle course [Using Reaper in the Spatial Sound Lab](https://moodle.rca.ac.uk/mod/scorm/view.php?id=33803). This course requires completing the [Spatial Sound Lab Induction.](https://moodle.rca.ac.uk/mod/scorm/view.php?id=33845).
You can also check out the [Reaper templates](https://github.com/XRRCA/SpatLab/tree/main/templates/reaper) available in this repository, instructions are in the README.md

# Getting Your Work Out There

European centres with spatial audio facilities

This list targets places where pieces can be performed, it doesn't include all the universities with more scientific spatial audio research facilities.

+ Call and response! London
+ Grenwich Uni, London
+ That place in highgate, London
+ BEAST, Birmingham
+ Belfast University
+ Northumbria University
+ ZKM, Karlsruhe
+ IRCAM, Paris
+ Spatial Sound Institute, Budapest
+ IEM, Graz
+ Hamburg Tech Uni

Places to check for calls

+ <https://spatialsoundinstitute.com/>
+ <https://sonicfield.org/>
+ <https://www.nottinghamcontemporary.org/exchange/sonic-continuum/>

# Locative Sound

Locative sound refers to sound art and music that is specifically designed for and responds to a particular physical space or location. It is a form of site-specific audio that uses the unique acoustic properties of a space to create an immersive and interactive sonic experience.

This can be done with various speakers and sensors scattered around a space which either requires direct input from the audience such as the use of mobile phones to contribute towards a cacophony of noise, or in passive way by tracking how many people are in a room to trigger sound.

_Some tools to look at:_

+ [IRCAM's Nu tool for collective sound making](https://ircam-cosima.github.io/soundworks-nu/#head)
+ [Make location based sound and music apps with Nodal](https://nodal.studio/#!/home)
+ [Add to an online soundscape using Echoes](https://echoes.xyz/echoes-creative-apps#creator)

# Realistic Acoustics in Virtual Spaces

Acoustics play a big part in how we hear and guage space. When working with video games or immersive experiances such as VR, acoustics can help increase the sense of immersion and movement through a story by changing how sounds are processed in different places in the virtual world.

Acoustics encompasses a variety of actions that affects how sound propgates through space, they include reverberance, occlusion, decay, portaling, and obstruction.

We are going to focus on Reverb for now, and later on go into more indepth methods.

## Reverb

Reverb, short for "reverberation," refers to the persistence of sound reflections in an environment after the original sound source has stopped emitting sound. It is a fundamental acoustic phenomenon that occurs when sound waves bounce off surfaces and objects in a space, creating a complex pattern of overlapping reflections. Reverb contributes to the sense of space and ambiance in an audio environment, adding depth, dimension, and character to the sound.

Key Characteristics of Reverb:

1. **Early Reflections**: These are the initial sound reflections that reach the listener shortly after the direct sound from the source. They provide information about the size and shape of the environment and help our brains perceive the spatial characteristics of the sound.

2. **Late Reverberation**: This is the prolonged and diffuse sound decay that occurs as the reflections continue to bounce around the space. Late reverberation gives a sense of the environment's size, materials, and overall sonic character.

3. **Decay Time**: Decay time refers to how quickly or slowly the reverb sound fades away after the sound source stops. Short decay times are characteristic of small, reflective spaces, while longer decay times are associated with larger, more acoustically "live" environments.

4. **Diffusion**: Reverb reflections become less defined and more diffuse over time due to the multiple interactions with surfaces and objects. This contributes to the sense of envelopment and spaciousness in a sound environment.

5. **Pre-Delay**: Pre-delay is the time interval between the direct sound and the onset of early reflections. It can be adjusted to influence the perception of distance and size of the space.

6. **Coloration**: Different materials and surfaces in a space can absorb or reflect certain frequencies of sound more than others. This can result in a colored reverb, where certain frequencies are emphasized or attenuated.

In music production creating analog reverb included using metal springs and plates to 

# Advanced Spatialisation Approaches
