[Link to File](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/blob/master/VisFeedback_testbed.m)  
Author: Dante

VisFeedback_testbed() is a script which creates an environment to test the elements created by 'presentation\dfSetVisFB()' and updated using 'presentation\dfUpdateVisFB()'.  

The window is a bare-bones example of how the visualizations and instructions will be presented to the participant, without any additional data recording, or behavioral testing requirements. This script includes sub-functions which outline the trial progression and organize the presentation/removal of visualization elements.  

One feature that is especially highlighted in this testbed is the ability to provide feedback to the participant about their loudness or vocal intensity. For more information about how to adjust these elements and others, please refer to the critical functions:  
[dfSetVisFB()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfSetVisFB())  
[dfUpdateVisFB()](https://github.com/djsmith17/Dissociating-Role-of-Feedback-in-Voice-Motor-Control/wiki/dfUpdateVisFB())

Sample Instructions to be used with loudness bar:  
● At the end of each trial, visual feedback will show you how loud you were vocalizing. As long as you maintain a normal speaking loudness, the bar will be green and fall between two horizontal lines. If you are too loud or too soft, the bar will turn red and go above or below the lines.   
● If the bar is too high, try to lower your volume on the next trial.  
● If the bar is too low, try to raise your volume for the next trial.  