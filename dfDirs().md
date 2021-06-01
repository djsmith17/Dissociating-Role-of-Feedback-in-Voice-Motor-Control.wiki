[Link to file](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/blob/master/Presentation/dfDirs.m)  
Author: Andres

I would recommend becoming familiar with this script first. dfDirs() organizes and sets the paths that the experiment procedures require. This function has two main goals. The first is to identify the host of the machine you are currently working on (essentially the name of the computer, e.g. CNS-WS5, or Dante-Laptop). If you need help identifying your computer’s hostname, run the following two lines in the MATLAB command window.  

`[~,host] = system('hostname');`  
`host     = deblank(host)`   

Once the hostname is identified, dfDirs checks a set of switch cases to set up the paths for the repo. You will notice that within each switch case are identical declarations for different folders. As a new user of this repo, you must manually set the directories of where you want the recorded files to go, where to access the saved data, where to store results, where the scripts should expect to find preliminary and helper files. Making sure this script is set up correctly will make the whole use of this repo much easier.