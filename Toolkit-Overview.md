The main structure of an experiment is defined with a variable configuration file. In this file you define your independent, dependent, and participant variables, and any blocking or randomization that needs to occur. 
Once the variable structure has been defined, you can write scripts inheriting from the toolkit’s base classes, customizing functions that are called automatically during the experiment. For each “stage” of the experiment (Experiment, Block, Trial), you can define custom behavior that interacts with your Unity scene. Examples of such customization might include a “welcome screen” before the experiment, a “thank you” screen after the experiment, a pause between each block of trials, and instructions before each trial. These customizations can be written very quickly.


![](https://github.com/BioMotionLab/ExperimentalFramework/blob/master/Documentation/WikiImages/image001.png)

The main requirement for setting up an experiment is defining what occurs during a trial. A trial script has access to each of the variables you defined in the config file, so you can set up objects in your scene using values from the independent variable and write results to the dependent variables.
After opening up the main Experiment Runner Window and hitting play in unity, a new experimental session is created, and a window appears prompting you for session details such as participant ID and which block order to use. 
The trial structure is displayed to double-check correctness, and then you can begin the experiment. The experiment runs, automatically running the custom code you defined above at the appropriate time. 
Steps to Creating an experiment:

1. Create new project, configure it, and import the BML Experiment Toolkit
2. Set up Unity Scene with required GameObjects etc.
3. Create and set up a VariableConfiguration file
4. Create a custom ExperimentRunner class and drag it on a GameObject.
5. Create a custom Trial Class, override at minimum the MainCoroutine() method for custom behavior
6. Reference the custom Trial class you created in the ExperimentRunner's inspector.
7. [Optional] Define custom Block or Experiment Classes.
8. Open the Runner window, press play in Unity, and run the experiment.
