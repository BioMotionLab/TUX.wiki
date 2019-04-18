To Define custom behavior  experiment, you need to create a new script and have it inherit from the `Experiment `class. 
You’ll have to import the appropriate namespace.
```csharp
using BML_ExperimentToolkit.Scripts.ExperimentParts

public class MyExperiment : Experiment {  }  
```
Implement the missing members to prevent errors (see `Trial `class for more info)

Customize it similarly to `Block`s and `Trial`s.

As a rule of thumb, it’s a good idea to follow the following structure:

#### In PreMethod():
* Initialize your experiment (calibration, etc.)

#### In PreCoroutine():
* Show instructions, welcome screen.
* Wait for user to do something before Experiment starts.
* Remember to yield return. (see coroutine section in this guide)

#### In MainCoroutine():
* No customization allowed (runs Blocks automatically)

#### In PostCoroutine():
* Wait for user to do something after Experiment.
* Thank you screen
* Remember to yield return. (see coroutine section in this guide)

#### In PostMethod():
* Finalize your experiment (confirm calibration still valid, etc.)	
