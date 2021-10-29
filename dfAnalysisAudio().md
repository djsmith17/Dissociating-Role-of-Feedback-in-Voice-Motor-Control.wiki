An = dfAnalysisAudio(dirs, An, AudFlag, varargin) performs frequency analyses on recorded audio data to measure the pitch contour on a number of recorded trials. The actual f0 measurement is done in the sub-function signalFrequencyAnalysis. The remainder of this script processes the f0-trace (for both Mic/Head) with the following steps:  
  
1: Identifying the baseline f0 value for each trial  
2: Normalizing each f0-trace by its baseline f0 value  
3: Parsing trials between perturbed and control trial types  
4: Sectioning each trial around the trigger values  
5: Taking the mean section of trials of a type  
6: Performing (if applicable) audio dynamics of the mean f0-trace  