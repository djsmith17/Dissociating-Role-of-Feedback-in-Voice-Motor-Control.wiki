Using a variety of hardware recording devices, leads to a variety of different delays between accompying signals. In the experiments described here, we used hardware as described in the following Figure 1.

<img src="https://raw.githubusercontent.com/wiki/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/media/SmithetalFig1.jpg"  width="590" height="654" />   

It should be noted that in the experiments performed with the above diagram, the post-amplified microphone and the post-amplified headphones are duplicated for this setup. To be specific a copy of the microphone signal that was captured by microphone (M) and amplified by the pre-amplifier (pA) and amplifier (Mic Amp) was sent to both the MOTU input as well as a NIDAQ input. Similarly, a copy of the headphone signal that left the MOTU output, and amplified by the headphone amplifier (Headphone Amp), was sent both to the participants headphones (H) as well as a NIDAQ input. By doing this the NIDAQ signals become a time-aligned representation of what is heard and produced by the participant. Importantly, these signals are also time-aligned with the Laryngeal Displacement Device (LDD) activation signal, and the pressure sensor (Ps) signal, both collected by the NIDAQ. That said, there are still sources of delay that are inherent in the system. Below is a explanation of each type of delay that is accounted for. The primary script which handles the time-alignment and delay-correction is called [MicHeadAlignProcess()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/MicHeadAlignProcess). 

## Data Recording and Analysis
The NIDAQ is a very important tool for the time-alignment of our signals, but does not offer high-fidelity signal for voice audio recordings, nor easy interfacing with audio processing tools like Audapter.  

After collecting a set of recorded audio trials, this experimental system will save two sets of recorded data, one of data from the NIDAQ, and one of data from the MOTU/Audpater. For this reason, this repo has two main analysis scripts, [dfAnalysisNIDAQ()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfAnalysisNIDAQ()) and [dfAnalysisAudapter()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfAnalysisNIDAQ()). Whenever, analysis is run on the raw data set, using [dfRunSubjAnalysis()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfRunSubjAnalysis()), the analysis script [dfAnalysisNIDAQ()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfAnalysisNIDAQ()) is always run first, followed by [dfAnalysisAudapter()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfAnalysisNIDAQ()) as seen [here](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/blob/d084d17bd8fad1e084c95cfac83d26f3413eb96d/Analysis/dfRunSubjAnalysis.m#L98).

To shorten a long explanation, [dfAnalysisNIDAQ()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfAnalysisNIDAQ()) returns a data structure `NiAn` which includes organized recorded data in separate fields. This NIDAQ analysis structure is submitted as an input to [dfAnalysisAudapter()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfAnalysisNIDAQ()) and used for calculating the delays between the recording methods. 

Once [dfAnalysisAudapter()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfAnalysisNIDAQ()) has begun setting up data structures, and it comes time to correct for the delays, the script which handles the delay-correction is called [MicHeadAlignProcess()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/MicHeadAlignProcess) and is run for each trial, as seen [here](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/blob/d084d17bd8fad1e084c95cfac83d26f3413eb96d/Analysis/dfAnalysisAudapter.m#L98). 

## Delay between NIDAQ and MOTU

## Delay between Microphones and Headphones

## Audio Alignment Result

<img src="https://raw.githubusercontent.com/wiki/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/media/TimingAlignmentExample.jpg" />   

