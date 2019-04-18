In the Extras folder inside the main toolkit folder, there are some useful tool that might be useful for running experiments. They are provided “as is” and are not documented. These tools were created to solve common  problems in our own experiments that we thought might be of use to others.
Here is a brief list of the extras

### BlackScreenFlasher 

this tool is useful for presenting a black screen to the camera or VR headset for a specified time. 

This might be useful for vision experiments or experiments where you’d like to present a blank delay between two stimuli.

### Instructions

This is a very simple tool for displaying instructions to participants. It runs off the `BmlEvent` architecture. A `BmlEvent` is raised with the specified text from anywhere in your code, and the display will show that text. 

### Stand here prompt

Mainly for VR applications, this tool will prompt the user to stand in a particular position and look in a specified direction before allowing the experiment to continue. Useful in your `PreCoroutine()` methods to ensure the participant is in the correct location for VR experiments.
