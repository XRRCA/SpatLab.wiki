# Online Sources for Audio

_Make sure that you adhere to the creators licensing and accred where used/edited/referenced (see [Creative Commons](https://creativecommons.org/licenses/) (CC) Licensing for more details)._

### Ambisonic

+ [Ambisonic Toolkit example files](https://www.ambisonictoolkit.net/download/recordings/) - _includes some stereo sources_.
+ [Oculus Ambisonics Starter Pack](https://developer.oculus.com/downloads/package/oculus-ambisonics-starter-pack)
+ [Rode Ambisonic Sound Library](https://library.soundfield.com/)

### Other formats e.g. stereo, mono, etc

+ [BBC sound archive](https://sound-effects.bbcrewind.co.uk/) - _very cool mixer feature to create own quick soundscapes in browser_
+ [British Library Sounds](https://sounds.bl.uk/)
+ [Sonniss game audio archives](https://sonniss.com/gameaudiogdc)
+ [Freesound](https://freesound.org/)

# Audio SDK/Packages

## Spatial Audio

Software packages for extending spatial audio in game engines, middleware (e.g. FMOD Studio), or on the web.

### WebAudioAPI

[Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Web_audio_spatialization_basics)

### JS Ambisonics

A JS library for first-order ambisonic (FOA) and higher-order ambisonic (HOA) processing for browsers, using the Web Audio API.

[Documentation](https://github.com/polarch/JSAmbisonics)

### Omnitone

Omnitone (by Google) is a JavaScript implementation of an ambisonic decoder that also allows you to binaurally render an ambisonic recording directly on the browser.
[Documentation](https://googlechrome.github.io/omnitone/#home)

### 3DTune-In AudioToolkit

3D Audio Spatialiser and Hearing Aid and Hearing Loss Simulation

[Download from releases](https://github.com/3DTune-In/3dti_AudioToolkit/releases/tag/M20221031)

### Microsoft HRTF Spatializer

A cross-platform spatializer plugin (supported on Windows and Android) that uses highly efficient spatial audio DSP processing algorithms.

[Download most recent package here.](https://github.com/microsoft/spatialaudio-unity/releases/tag/v2.0.37)

### Oculus Spatializer

Package which comes with the [Oculus Integration](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022) package needed for developing for Meta (Oculus) Quest 2, but also seperately [here](https://developer.oculus.com/downloads/audio/)

### Resonance Audio (**DEPRECIATED** But still works)

Package by Google, which ha since been archived. Includes SDKs for Unity, Unreal, and also a JavaScript library for Web Audio Applications. Resonance Audio [simulates how sound waves interact with human ears](https://resonance-audio.github.io/resonance-audio/discover/concepts#simulating-sound-waves-interacting-with-human-ears) and their [environment](https://resonance-audio.github.io/resonance-audio/discover/concepts#simulating-sound-waves-interacting-with-their-environment).

[Download](https://resonance-audio.github.io/resonance-audio/develop/downloads.html)

### Project Acoustics

Wave acoustic engine for Unity and Unreal by Microsoft, following the research from Project Triton. It models waves rather than traditional raycasting to simulate occlusion, obstruction, portaling and reverberation. Incredibly realistic.

Things to note:

+ You have to _bake_ this data prior to runtime. This means that you can't have dynamic geometry in the scene (environment objects moving won't change the acoustic space).
+ The _baking_ process takes place either locally on a Windows/Linux System set up with Docker (Need a PC with a lot of CPU cores, doesn't compute on the GPU).
+ Can also _bake_ on the cloud using Azure Cloud Services (This costs money £££).

[Github](https://github.com/microsoft/ProjectAcoustics)

### Steam Audio

Pretty buggy, going to wait until had a proper look at before providing support.
[HomePage](https://valvesoftware.github.io/steam-audio/)
[GithubReleases](https://github.com/ValveSoftware/steam-audio/releases/tag/v4.1.3)

# Plugins

All plugins are free unless stated otherwise.

## Ambisonics (Spatial Audio mixing)

+ [IEM Plugin Suite](https://plugins.iem.at/)
+ [SPARTA Plugins](https://leomccormack.github.io/sparta-site/)
+ [Blue Ripple Sound 03A](https://www.blueripplesound.com/o3a_core)
+ [Ambisonic ToolKit](https://www.ambisonictoolkit.net/)
  + First Order Ambisonics (FOA) JS plugins for Reaper with lovely GUIs and interesting functions you can run on the soundfield which make it useful for follying soundscape for 360 video.
  + UGens for SuperCollider.

## Audio FX

+ [Valhalla](https://valhalladsp.com/) plugins, the free ones are Space Modulator, Freq Echo, and Super Massive which are great for ethereal soundscapes.
+ [PaulXStretch](https://sonosaurus.com/paulxstretch/) mad timestretch, from the paulstretch algorithm found in Audacity.
+ [PlugData](https://plugdata.org/) PureData wrapped in a lovely interface with additional libraries which make it feel like Max/MSP but FREE! Also able to load as a VST or LV2 in a DAW of your choice so a bit similar to Max4Live in Ableton.
+ [PanCake](https://www.cableguys.com/pancake.html) fun little stereo panner which can be beat synced.

## MIDI/Instruments

+ [Vital Synth](https://vital.audio/) Classic synth engine that has plenty of free features to get into audio synthesis.
+ [Cardinal](https://github.com/DISTRHO/Cardinal) free open-source build of VCV rack - modular/eurorack synth emulator which can be ported as a plugin or standalone.
+ [GateLab](https://audiomodern.com/shop/plugins/gatelab/) fun little sequencer for quickly drawing up patterns.

# Guidelines for working with Ambisonics

## Unity

[Unity Documentation on Ambisonic Audio Support](https://docs.unity3d.com/Manual/AmbisonicAudio.html)

## Unreal

[Documentation for Ambisonics](https://docs.unrealengine.com/4.27/en-US/WorkingWithAudio/Nativesoundfield/)

## Youtube

[Google's documentation of requirements](https://support.google.com/youtube/answer/6395969#zippy=%2Cspatial-audio-requirements%2Cminimum-requirements-for-spatial-audio)