# Digital Audio Basics

Sound is a vibration in the air around us that we receive at our ears (and decode in our brains). Digital audio is simply ‘sound (accurately) described by numbers’. Digital audio is simply another means of encoding the air pressure vibration that is sound so that we can transmit or alter it.

This flow diagram shows how analogue signals are digitized to make digital audio signals.

![Alt text](resources/Fundamentals-of-sound/sampling.png)

Sampling is the process of changing the continuously varying (analogue) signal into a discrete set of digital readings (number values for specified time intervals). The process in the image above shows an audio signal being sampled at a regular rate: this reads off the size (amplitude) of the air pressure variation for each time interval. We then have numbers that embody a simplified representation of the original audio (depending on how accurate our sampling system is). Accuracy in sampling depends on two things: amplitude resolution (bit depth) and frequency resolution (sample rate). Common numbers for good quality recordings include:

Bit depth: 16, 24, 32

Sample Rate: 44.1 kHz, 48 kHz, 96kHz (kHz = kilo-Hertz, so at 48 kHz a signal is sampled 48000 times per second).

***

## Audio Files

There are many different digital audio file types out there, here we go over the main ones you would use when making spatial sound in the studio. One of the key things to pay attention to is whether you are using Lossy or Lossless audio files.

### Lossy Audio Formats

With lossy files some of the audio data is discarded as the original recording is compressed. Lossy formats often get used by streaming services like Spotify, and they are the preferred format on iTunes. Their small file sizes make them easy to download or stream.

_Examples of lossy file types: AAC, MP3, OGG, WMA_

### Lossless Audio Formats

When recording and mixing, having the highest quality possible is ideal. With lossless file types all the sound information is preserved and stored. Lossless files give the highest quality possible, but they eat up your storage as you work.

_Examples of lossless file types: FLAC, ALAC, AIFF, WAV_

### Compatibility

As you being to make compositions using different files and systems you may run into issues where certain file types are not natively supported on the machine you are using, i.e. FLAC on Mac. So just be aware to check that the files you want to use are compatible with the hardware and software you will use in your workflow.

***

[Return to Fundamentals of Sound and Music Technology](Fundamentals-of-Sound-and-Music-Technology)

***
