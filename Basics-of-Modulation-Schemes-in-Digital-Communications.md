# Basics of Modulation Schemes in Digital Communications
_Group 9: Christopher Jayadi, David Feng_

## Introduction
Knowledge today is accessible from no further than the nearest device, but have you ever wondered how your devices manage to access information online so effortlessly? We often take this for granted but it’s incredible how we’ve engineered communications with the capability to transmit vast amounts of data across vast distances without any loss of information. A modulation scheme, or the method we use to organize data for transmission, is one key factor in our ability to transmit information.

![](https://assets.rbl.ms/34160041/origin.jpg)
Fig. 1 Communications Graphic [1]

## Background on Bits and Symbols
Before diving into the various types of modulation schemes, it is important to first understand how data is stored on devices. Information is encoded in bits, with each bit’s value stored as a 0 or 1. The more bits sent, the more information available. In communications, m bits are typically organized into 2m symbols, with each symbol represented by a waveform. In an ideal world, sending information is errorless and instantaneous, but in reality, signal interference comes into play and messes with the electromagnetic waves that carry the information over time. This is where the need for modulation schemes comes in. By assigning a symbol to different waveforms, we can increase bitrate by a factor of m to send more information without increasing the frequency of the waveforms, which can be costly and is often regulated.

## Overview of Various Modulation Schemes
When designing waveforms for modulation schemes, a carrier wave is modulated to encode information. The carrier wave is typically set at a high frequency for a high symbol rate and combined with a message waveform for information; this message waveform is the target of a modulation scheme. The three main ways to encode information into the message waveform are through modifying amplitude, phase, and frequency, with the basic digital modulation schemes being Amplitude Shift Keying (ASK), Phase Shift Keying (PSK), and Frequency Shift Keying (FSK), where shift keying refers to the switching between symbols. These modulation schemes can be plotted into a constellation diagram for visualization, in which M symbols are represented as M points. Distance to the origin is energy normalized to average symbol energy, while the angle to each point represents the phase or frequency.

![](https://content.cdntwrk.com/files/aHViPTExODYyNSZjbWQ9aXRlbWVkaXRvcmltYWdlJmZpbGVuYW1lPWl0ZW1lZGl0b3JpbWFnZV82MTViNTNiNGU4MmRlLnBuZyZ2ZXJzaW9uPTAwMDAmc2lnPWUyMzRjZjMxNGJjMWQ0MjYzNDJkZTdmMDNmMmI3ZTli)
Fig. 2 Difference of Phase, Frequency, and Amplitude Shift Keying [2]

### Amplitude Shift Keying (ASK)
In amplitude shift keying (ASK), the amplitude of the message waveform is modified to carry information with a symbol assigned to each waveform. To represent binary signals, a digital “1” can be represented as maximum amplitude, while “0” can be represented as minimum amplitude. This can be implemented by turning the signal on and off like morse code, known as on-off keying, with the disadvantage of putting stress on the systems and inducing noise in the signal. Typically, a continuous signal is modulated in amplitude to mimic this effect, known as modulation. This effect can be replicated to more than two levels of amplitude for M symbols, (M-ASK), however this is less common due to accuracy due to noise. ASK modulation has the advantage of being very simple and therefore cost-effective to implement. This comes at the cost of noise sensitivity and inefficiencies with power, making it more suitable for short range and imprecise communications.
 
Another form of amplitude modulation is pulse width modulation (PWM) and pulse position modulation (PPM), which vary the signal amplitude at various points in the signal period to create pulses. PPM specifically generates period uniform pulses in positions determined by the comparison of the message signal to a sawtooth generator. This works well with low-power and limited systems that need basic communications.

![](https://pysdr.org/_images/ask_set.png)
Fig. 3 Example of ASK Constellation Diagram [3]

### Phase Shift Keying (PSK)
For Phase Shift Keying (PSK), specific phases of the message waveform are assigned a symbol. These M symbols are typically distributed evenly through 360 degrees and can be represented by an M-PSK constellation. Using phase to carry information has the advantage of not relying as heavily on signal strength, unlike an M-ASK modulation scheme that depends entirely on signal strength. Instead, PSK modulation has the disadvantage of phase delay error where significant phase changes caused by the environment of the signal can result in significant errors in the received bits. This is further exacerbated as the number of symbols increases, reducing the margin of error in phase. One way to correct for this is to use phase information of the carrier wave but differing frequencies may result in different phase delays.

![](https://i0.wp.com/www.gaussianwaves.com/gaussianwaves/wp-content/uploads/2020/07/MPSK-signal-space-constellations.png?w=883&ssl=1)
Fig. 4 Example of PSK Constellation Diagram [4]

### Quadrature Amplitude Modulation (QAM)
As the number of bits per symbol increases, the number of symbols necessary increases exponentially. As a result, using M-ASK or M-PSK modulation schemes alone will cause energy usage to also climb exponentially to maintain the same accuracy. One potential solution is to combine the two using Quadrature Amplitude Modulation (QAM), in which two orthogonal waveforms with varying amplitudes are used to key in different symbols. In this configuration, the constellation’s points are arranged in a square. Using M-QAM allows many more symbols to fit into a constellation as, rather than having a fixed phase or a fixed amplitude, both can be modified to reduce the constellation size and therefore average symbol power. On the other hand, this increases device complexity and subsequently cost.

Amplitude-Phase Shift-Keying (APSK) is a similar modulation scheme that works nearly the same as QAM, with a difference in how the constellation is arranged. Rather than symbols being arranged in a square grid, symbols are arranged in a polar grid that can situationally reduce energy consumption. An additional disadvantage over QAM is that scaling up the number of symbols runs into many of the same overcrowding issues that PSK runs into.

![](https://i0.wp.com/www.gaussianwaves.com/gaussianwaves/wp-content/uploads/2019/06/Signal-space-constellations-for-16-QAM-and-64-QAM.png?w=946&ssl=1)
Fig. 5 Example of QAM Constellation Diagram [5]

### Frequency Shift Keying (FSK)
An alternative to using ASK or PSK modulation techniques is frequency modulation, which assigns a symbol to different signal frequency offsets. This has the advantage of complete signal orthogonality for improved accuracy, provided the frequency shifting is accurate and far apart enough for signals to not overlap in the frequency domain due to noise. In addition, amplitude and phase are irrelevant to receive information, so long as the signal is strong enough to be read. On the other hand, device complexity also increases to accommodate for the frequency switching and the higher signal frequencies typically reduce the range of the signals as real life signals decay proportional to frequency.

## Metrics to Compare Modulation Schemes
When considering which modulation scheme is best suited for a device, it is important to have some objective measures for comparison. One critical parameter is the bitrate required for an application given the maximum frequency and bits per symbol that the processing hardware can handle. Minimizing bit error probability is also important for operation, tying into the energy consumption per bit transmitted and the spacing between symbols. Overall, the stronger the signal, the less likely noise will change a symbol, which translates to more power required. On top of this, more complex modulation schemes will require more complex hardware to handle the processing. When it comes to choosing the correct modulation scheme for an application, it boils down to tradeoffs between power consumption, error rates, transfer rates, and complexity, not to mention the strict regulations if communication is done wirelessly.

## Conclusion and a High-Level Overview of Digital Communication Systems
When looking at the overall implementation of a communications system, modulation schemes make up only a small portion of what makes communication possible. There are many more considerations beyond modulation schemes necessary for communications, such as encoding extra bits for error detection, the channels used for communications, and even the circuitry used to actualize the modulation scheme itself. However, despite being a small fraction of the entire system, modulation schemes are essential for information to be received accurately at a low cost in a timely manner.

![](https://media.geeksforgeeks.org/wp-content/uploads/20200824101738/digital.png)
Fig. 6 Overview of Digital Communications System [6]

## References
[1] N. Apadula, “Advance Your Skills in Wireless Communication Technologies,” IEEE.org, [Online]. Available: https://spectrum.ieee.org/wireless-communication-technologies-courses.  

[2] Z. Xia, “What is QAM?,” Huawei, [Online]. Available: https://info.support.huawei.com/info-finder/encyclopedia/en/QAM.html. 

[3] M. Lichtman, “A guide to SDR and DSP using python,” PySDR, [Online]. Available: https://pysdr.org/content/digital_modulation.html.

[4] Mathuranathan, “MPSK modulation: simulate in Matlab & Python.” GaussianWaves, [Online]. Available: https://www.gaussianwaves.com/2012/07/simulation-of-m-psk-modulation-techniques-in-awgn-channel/.

[5] Mathuranathan, “QAM modulation: simulate in MATLAB & Python,” GaussianWaves, [Online]. Available: https://www.gaussianwaves.com/2012/10/qam-modulation-simulation-matlab-python/. 

[6] S. Jena, “Difference between Analog and Digital Communication,” GeeksForGeeks, [Online]. Available: https://www.geeksforgeeks.org/difference-between-analog-communication-and-digital-communication/.