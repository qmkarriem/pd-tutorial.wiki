# What is Digital Audio?
All digital audio signals are represented as series of numbers. We can think of the series of numbers as a set. Each number in the set is called a sample, and represents an amplitude at a specific index (or address) to define a specific sequence. Sample addresses start at zero and increase as positive integer values. In music and audio, we often refer to a ‘sample’ as a complete audio file, or a section of an audio file. For the purposes of this course, we’ll refer to a sample as a single value within the sequence of a digital signal.

![Samples](https://github.com/qmkarriem/pd-tutorial/blob/master/images/samples.png?raw=true)

**Sample Rate**
Though the diagram above only displays about a dozen samples, a typical audio recording will have millions. What we think of as 'CD Quality' audio uses 44,100 samples for every second of audio (44.1 kHz). In recording, we can think of the sample rate as the number of 'snapshots' we take of the microphone's diaphragm position each second. Higher and lower sample rates are common depending on the application. Higher sample rates come closer to approximating a continuous signal.

**Bit Depth**
Each sample is a numerical value stored using some number of bits. We refer to the number of bits used for a recording as its bit depth. 'CD quality' recordings have a bit depth of 16. The more bits we use to store each sample, the more potential we have for subtle differences from sample to sample. This translates to higher resolution or "fidelity" in recording and playback. The next sections will uncover why that is.

***
# Analog to Digital Conversion
When recording, a sample represents the position of the microphone’s diaphragm at a specific moment in time. Similar to our ear drums, a microphone’s diaphragm is a sensitive physical sensor that moves in response to changes in air pressure (sound).

The microphone’s other components convert the physical movement of the diaphragm into an analog electrical signal. The signal at this stage is called analog because it is continuous in the same way that the fluid motion of the diaphragm and the changes in air pressure are - it is ‘analogous' to the physical phenomenon it represents.

Our computers, sound cards and audio interfaces have a specialized component inside them called an analog-to-digital converter (ADC). The ADC takes snapshots of a continuous signal at regular time intervals, usually tens of thousands per second. Each snapshot represents the amplitude of the analog signal at that point in time - this is a sample. Each sample is stored using some number of bits - the bit depth. Using more bits to store this data allows the computer to record a more precise measurement of the diaphragm’s position at any given point in time.

You might also see a digital signal referred to as a ‘discrete-time’ signal. Each sample within the signal is separate and represents a discrete moment in time. If the playback system for our digital signal moves quickly enough through the samples, we perceive them as a continuous stream - in the same way that we visually perceive a series of still video or animation frames as continuous motion.

To fully conceptualize what a digital audio signal really is, it can be helpful to visualize a modern recording chain. Given a typical digital recording setup: 

1. A microphone's diaphragm picks up displacements in the surrounding air molecules as sound waves propagate through. 
1. The microphone converts this kinetic energy to an analogous, continuous electrical signal. 
1. A pre-amplifier boosts this electrical signal into useful ranges for converters, recorders and playback systems. 
1. An analog-to-digital converter (ADC) takes "snapshots" of the continuous signal. 
1. Each snapshot's amplitude value and order (index) is stored on a digital storage device (hard drive). We call each of these snapshots a sample, and rate at which they are taken (or played back) the sampling rate. The series of stored individual amplitudes constitutes our digital recording.

***
# Digital to Analog Conversion
When playing back a recording or generating tones, our cellphones, MP3 players, computers, audio interfaces and other digital audio devices use an internal component known as the Digital to Analog Converter (DAC). This component reads a digital signal and converts the individual samples to a continuous electrical signal. This electrical signal is converted to kinetic energy in our speakers or headphones to move the cones and create disturbances in the air molecules between the speaker cones and our eardrums.

The DAC converts discrete digital signals to continuous electrical ones, and our speakers / monitors convert continuous electrical energy to the kinetic energy and air disturbances that we can hear.

***
# The First DSP Objects to Know
**[osc~]**: Cosine Wave Oscillator: This DSP object outputs a digital signal as a rapid stream consisting of individual decimal numbers between -1 and 1, generating a cosine wave with an amplitude of 1. You need to specify the frequency of the oscillation for it to do anything.

![osc Object](https://github.com/qmkarriem/pd-tutorial/blob/master/images/oscObject.png?raw=true)

**[dac~]**: Digital to Analog Converter: This DSP object communicates incoming signals to your computer or audio interface’s digital-to-analog converter, so you can hear them. We can specify which channels to send output to, but it defaults to channels 1 and 2 (left and right stereo).

![dac Object](https://github.com/qmkarriem/pd-tutorial/blob/master/images/dacObject.png?raw=true)

**[adc~]**: Analog to Digital Converter: This DSP object receives signals from your computer or audio interface’s analog-to-digital converter, so you can use live audio in your patches. We can specify which input channels to receive audio signals from, but it defaults to channels 1 and 2.

![adc Object](https://github.com/qmkarriem/pd-tutorial/blob/master/images/adcObject.png?raw=true)

***
# Arguments
The numbers we place into the object boxes along with the object name are called arguments. Arguments are default values that an object should use. Arguments mean different things in the context of different objects. As we can see, the [osc~] object can take a numerical argument that represents the frequency of the cosine oscillator. The [adc~] and [dac~] object also take numerical arguments, but in this case they can use a series of values separated by spaces (we’ll see series of values separated by spaces again later on - this is called a list). Each one represents a channel to send or receive audio signals to be used in our patches or played through our speakers.

***
# Samples, Amplitude, and Bit Depth

A couple things should be clear by now:

1. Using more bits allows for more variation in the data represented.
1. We can map bits to anything (including colors, text characters, or other kinds of numbers).

When we send signals to our digital-to-analog converter in PD, we’re just sending it a stream of numbers, one number at a time. The sample rate we select determines the speed at which we send each successive number. The stream of numbers we send is converted to an electrical signal that moves the speaker cones back and forth.generating sound. 

In PD, we will be dealing with digital amplitude as a range of decimal values between -1 and +1: signals with peak and RMS amplitudes close to -1 and +1 will be loud, while signals with peaks above +1 or below -1 will clip. Signals with positive and negative values closer to zero will be soft. 

When dealing with amplitudes in PD, you should think of the number 0 (mid-point of the range between -1 and +1) as a speaker cone at rest - no sound. Think of -1 as a speaker cone moving fully inward toward the cabinet, and +1 as a speaker cone moving fully outward away from the cabinet. 

![Speaker Cone](https://github.com/qmkarriem/pd-tutorial/blob/master/images/speakerCone.jpg?raw=true)

Our bit depth helps us specify all the points in between: a signal with a very low bit depth will have the speaker cone jumping around quickly and unnaturally, generating digital noise we may or may not find desirable. Imagine a 2-bit audio recording. We know that there only four 2-bit numbers that exist: 00, 01, 10, and 11. For a two bit recording, we'd divide the amplitude range between -1 and +1 into just four parts, and assign each possible bit to a corresponding decimal value, and our converter would "round" every sample we recorded to one of those four possibilities. The resulting recording would sound nothing like the source.

A 16-bit digital signal will split the range of decimal numbers between -1 and +1 into 65,536 parts and assign every possible 16-bit number to a different possible amplitude in that range. Every sample in a 16-bit recording will have one of these values - this value is the sample. Remember this: A sample is just one number in a series of numbers. A higher bit depth means smoother and more natural transitions in speaker cone positions from moment-to-moment.