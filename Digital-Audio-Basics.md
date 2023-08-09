# Digital Audio Basics

Sound is a vibration in the air around us that we receive at our ears (and decode in our brains). Digital audio is simply ‘sound (accurately) described by numbers’. Digital audio is simply another means of encoding the air pressure vibration that is sound so that we can transmit or alter it.

This flow diagram shows how analogue signals are digitized to make digital audio signals.

![Alt text](resources/Fundamentals-of-sound/sampling.png)

Sampling is the process of changing the continuously varying (analogue) signal into a discrete set of digital readings (number values for specified time intervals). The process in the image above shows an audio signal being sampled at a regular rate: this reads off the size (amplitude) of the air pressure variation for each time interval. We then have numbers that embody a simplified representation of the original audio (depending on how accurate our sampling system is). Accuracy in sampling depends on two things: amplitude resolution (bit depth) and frequency resolution (sample rate). Common numbers for good quality recordings include:

Bit depth: 16, 24, 32

Sample Rate: 44.1 kHz, 48 kHz, 96kHz (kHz = kilo-Hertz, so at 48 kHz a signal is sampled 48000 times per second).

## Dealing with Audio in Blocks

In the context of digital signal processing (DSP) for audio, block sizes and latency are important concepts that relate to the processing of audio signals in a computational system, such as a computer or a DSP chip. Let's delve into each of these concepts:

<img src="resources/Fundamentals-of-sound/block-diagram.png"  width="60%" height="60%">

## Block Sizes

In digital signal processing, audio signals are typically processed in discrete chunks or blocks of samples. A sample is a single data point representing the amplitude of the audio signal at a specific point in time. Block sizes refer to the number of samples that are processed together as a group. These blocks are processed simultaneously, and various DSP operations, such as filtering, modulation, or analysis, are performed on each block. The block size affects the processing efficiency and the frequency resolution of the DSP operations.

The choice of block size is a trade-off between processing efficiency and time-domain accuracy. Larger block sizes can lead to more efficient computation, as processing multiple samples at once can take advantage of parallel processing capabilities. However, larger block sizes also introduce a delay in processing since the system needs to collect a sufficient number of samples before processing can begin. This delay is known as processing _latency_.

## Latency

Latency in DSP for audio refers to the delay or time lag introduced by the processing of audio signals. It is the time it takes for an audio signal to travel through the DSP system from input to output. Latency can be a critical factor in real-time audio processing applications, such as live sound reinforcement, music production, or interactive audio applications, where low-latency processing is essential to maintain the natural feel and synchronization of audio.

Low latency is achieved by minimizing the processing time required for each block of samples. This can be accomplished by using smaller block sizes, optimizing algorithms, and using hardware or software techniques that reduce computational overhead. In some cases, specialized DSP chips or audio interfaces with dedicated processing capabilities are used to achieve ultra-low latency.

However, reducing latency must be balanced with the computational load and efficiency of the system. Extremely low-latency systems may require more processing power and resources, which can lead to higher costs or limitations in the complexity of processing that can be applied.

In summary, block sizes and latency are crucial considerations in digital signal processing for audio. Block sizes impact processing efficiency and frequency resolution, while latency affects the delay introduced by processing. Striking the right balance between these factors is essential to achieve optimal audio quality and responsiveness in real-time audio applications.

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
