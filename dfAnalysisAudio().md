[Link to file](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/blob/master/Analysis/dfAnalysisAudio.m)  
Author: Dante Smith

`An = dfAnalysisAudio(dirs, An, AudFlag, varargin)` performs frequency analyses on recorded audio data to measure the pitch contour on a number of recorded trials. The actual f0 measurement is done in the sub-function signalFrequencyAnalysis. The remainder of this script processes the f0-trace (for both Mic/Head) with the following steps:  
  
1. Identifying the baseline f0 value for each trial  
2.  Normalizing each f0-trace by its baseline f0 value  
3. Parsing trials between perturbed and control trial types  
4. Sectioning each trial around the trigger values  
5. Taking the mean section of trials of a type  
6. Performing (if applicable) audio dynamics of the mean f0-trace  

INPUTS  
`dirs` : Structure of the file directories set for the computer in use.  
`An` : Structure of analysis variables to be shared between analysis steps
`AudFlag` : Boolean flag for running frequency analysis. Can turn this off if you dont want to reanalyze and just want to resort/organize.  
`adFlag` : Boolean flag for performing audio dyanamics analytics.  
`f0Flag` : Boolean flag for performing f0-trace calculation, or load previous version?  

OUTPUTS  
`An` : Structure of analysis variables

This function has the following subfunctions
* initAudVar
* setFreqAnalVar
* signalFrequencyAnalysis
* identifyf0Bounds
* SimpleAutoCorr
* smoothf0
* normf0
* parseTrialTypes
* sectionData
* round2match
* meanAudioData
* InflationResponse
* InflationResponseStruct
* PitchShiftReflexResponse

This function expects that the input An contains the following fields
* An.curSess
* An.f0Type
* An.f0AnaFile
* An.f0b
* An.gender
* An.sRate
* An.allIdxPreProc
* An.audioM
* An.audioH
* An.expTrigs
* An.trialType