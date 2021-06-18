[Link to file](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/blob/master/Presentation/dfRecBaselineVoice.m)  
Author: Dante

dfRecBaselineVoice() records short samples of audio in a very similar manner as the the main experimental scripts such as [dfRunSFPerturb](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfRunSFPerturb()), but without the voice loudness feedback, and no perturbations. This script however is used for two express purposes: (1) To record samples of a participants voice before experimentation and (2) for calibrating baseline microphone levels before the start of an experiment involving (1). When the script is run, a dialogue appears to select which use case you want to use. Here are further instructions for each use case:

## Baseline Voice
When baseline voice is selected...

## Calibrate Microphone
When calibrate microphone is selected, a second dialogue box appears. This will prompt you to enter in the decibel reading of a sound source that your microphone will record. This will give the script and the calibration file of how loud the source is at the distance it is being measured. This script will take three measurements of the source and provide the average loudness and fundamental frequency of the source. It will also save the calibration file in a results folder to be referenced at other parts of the experimental process. 

