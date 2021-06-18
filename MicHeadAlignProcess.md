[Link to file](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/blob/master/Analysis/MicHeadAlignProcess.m)  
Author: Dante

MicHeadAlignProcess(analysisVar, trialVar) is a class which handles the time-alignment between audio signals collected in individual trials of sensorimotor experiments. This handles the measurement of a number of useful output measures

This calculates delays between the Audapter and NIDAQ microphone recordings, as well as the delay between the Microphone and Headphones in the Audapter recordings. This function is currently called from the following function:
-dfAnalysisAudapter
-dfInspectRawData

dfInspectRawData is meant to be a real-time visualization of the dynamics of this class.

dfAnalysisAudapter is run during data analysis without any iterim visualization and quality assurance. However, running this script in debug mode

analysisVar is a structure of variables from the overall experiment and expects the following (3) fields.
-expType   : The Experiment Name (e.g. 'Auditory Perturbation_Perceptual')
-sRate     : Sampling rate of recordings
-frameLen  : Frame length of recordings

trialVar is a structure of variables from the specific trial being processed and expects the following (14) fields.
-AudFB
-rawMic
-rawHead
-rms
-auTrigs
-fsNi
-trialTimeNI
-expTrigsNI
-timeNI
-rawMicNI
-pressureNI
-pressureTrigs
-presLagTimes
-presRiseTimes