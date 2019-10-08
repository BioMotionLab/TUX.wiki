
# Tutorial Experiment Part 2

* [Part 1](TutorialExperiment.md)
* [Part 2] 

In the previous section we learned how to get a project set up for an experiment, create the basic experiment components, define variables, and run an experiment. But our experiment doesn't DO anything yet. In this section we'll define some custom behaviour for our experiment.


# Define what happens in a trial

Now that we have configured our project and basic experiment, we have to define what occurs in a trial. We edit the Trial script that the helper tool created for us. The Trial script inherits from the toolkit's built-in `Trial` Class that contains all the functionality for creating and running trials for us. We simply must extend this base functionality to define the behavior unique to our experiment.

Open the trial script in an editor like Jetbrains Rider or Visual Studio (It should be called TutorialTrialScript.cs). 

You'll see the following code (I've deleted most the comments here for clarity):


```csharp
public class ___TrialClassName___ : Trial {
    
    // Constructor
    public ___TrialClassName___(ExperimentRunner runner, DataRow data) : base(runner, data) {
        
    }

    protected override void PreMethod() {}

    protected override IEnumerator PreCoroutine() {
        yield return null;
    }

    
    // Main Trial Execution Code.
    protected override IEnumerator RunMainCoroutine() {
        
        bool waitingForParticipantResponse = true;
        while (waitingForParticipantResponse) {  
            if (Input.GetKeyDown(KeyCode.Return)) { 
                waitingForParticipantResponse = false;  
            }
            yield return null; 
        }
        
    }

    
    protected override IEnumerator PostCoroutine() {
        yield return null;
    }

    protected override void PostMethod() {
    }
}
```

The `RunMainCoroutine()` part is the important part. This is the main execution code of our trial where we will define what happens in our trials. This method is a Coroutine, which means it needs to have at minimum one yield return statement. If you don’t know about coroutines, there is a [section in the documentation](Coroutines-and-IEnumerators.md) explaining them. 
 
Let’s start simple and just have it print something to the console. inside the `MainCoroutine()` method type the following code. Remember to `yield return null` at the end.

```csharp
    protected override IEnumerator RunMainCoroutine() {
        Debug.Log("Press the return key please!");  // <- ADD THIS LINE

        bool waitingForParticipantResponse = true;
        while (waitingForParticipantResponse) {  
            
            if (Input.GetKeyDown(KeyCode.Return)) { 
                waitingForParticipantResponse = false;  
            }
            yield return null; 
        }
        
    }
```

Now each trial should output that text once before waiting for the return key.

Let’s run our experiment from the runner window again to see if it worked. Check the console window for the output. If you don't see the console window, open it using **"Window" menu > General > Console**. Make sure all the scripts are saved first!

# Setting up the Stimuli

Now that we have our trial structure set up, we need to create some objects to use as stimuli.
1. Let’s first position our main Camera to 0,0,0, and have it pointing along the Z axis. 
    1. Click the Main Camera in the scene and reset its transform component.
2. Let’s create the object that will be the model to which participants are trying to match.
    1. Create a Capsule `GameObject`, Name it ModelObject
    2. We want the model to be off to the side. 
        1. Set its X position to 2
3. Let’s create the stimulus object
    1. Create a 2nd Capsule `GameObject`, Name it SimulusObject
4. Now we need a materials to change the stimulus color. 
    1. To create material Right-click on folder > Create > Material
    2. Create a 3 materials in the experiment folder, call them RedMaterial, BlueMaterial, GreenMaterial
    3. For each material, in its inspector, click the little color next to the albedo, and change it to red/blue/green.

# Referencing GameObjects in your experiment

Now that we’ve set up the objects and materials for our stimuli, we need to be able to reference them in our scripts. We use our experiment runner as our main window to our scene.
1. Open the `TutorialExperimentRunner `script.
    1. Create public fields for the two capsules and the 3 materials.
    2. It should look like this:

```csharp
using BML_ExperimentToolkit.Scripts.ExperimentParts;

public class TutorialExperimentRunner : ExperimentRunner
{
    public GameObject Stimulus;
    public GameObject Model;

    public Material Red;
    public Material Blue;
    public Material Green;
}
```

2. In the scene, click on the experiment object,
    1. In the inspector you should see fields now. 
    2. Drag the appropriate items into the fields
    3. It should look like this:

![Inspector for experiment object ](https://github.com/BioMotionLab/ExperimentalFramework/blob/master/Documentation/Tutorials/Images/image019.png)

3. Now we need to reference these in our trial script. We could put this code inside our main coroutine method,  but this makes more sense in a setup method since it doesn’t happen during the trial, but rather before each trial.
    1. Open the `TutorialTrial` script.
    2. We want to override the `PreMethod `method, which is not a coroutine and is used for setting up a trial. It gets automatically called at the start of each trial.

```csharp
protected override void PreMethod() {}
```

    3. Now we need a reference to our custom `TutorialExperimentRunner` and the objects we defined in it.
    4. Let’s create a field in `TutorialTrial` to store a reference to it.
    5. The base `Trial` class already has a reference to it named `Runner`, but it’s not stored as our custom runner but a generic `ExperimentRunner`. We need to cast it to our custom class `TutorialExperimentRunner`.
    6. We do the cast in the `PreMethod`. See the code below (some previous code not shown). 
 
```csharp
public class TutorialTrial : Trial
{
    public TutorialTrial(ExperimentRunner runner, DataRow data) : base(runner, data) {
    }

    TutorialExperimentRunner tutorialRunner;

    protected override void PreMethod() {
        tutorialRunner = (TutorialExperimentRunner)Runner;
    }
}
```

4. Now we can reference our scene’s objects to set them up. But how do we know what size, distance, and color to use? Our Trial object has a Data object that stores the values for each trial. We access our variables stored in this Data object to set up each trial properly. However, remember we defined distance as a block variable. We’ll set that up with our blocks later.
5. Let’s set the color first.
    1. We want to access the value for our Color variable for each trial:

```csharp
string colorString = (string)Data[“Color”];
```
 
6. note the cast to a string. This is necessary to remind C# that your `Color` variable in the config file is actually a string.
7. Now we want a switch statement to set the stimulus’ material to the correct color. See the code below:
8. Save and run the experiment. You should see it quickly run through the trials and the cylinder flashes different colors.
9. Now let’s adjust the size in the `PreMethod `as well
10. Your code should look something like this:

```csharp
    protected override void PreMethod() {
        tutorialRunner = (TutorialExperimentRunner)Runner;

        //Get this trial's value for the Color variable
        string colorString = (string) Data["Color"];

        //Set the material of the stimulus to the color
        MeshRenderer stimulusMesh = tutorialRunner.Stimulus.GetComponent<MeshRenderer>();
        switch (colorString) {
            case "Red":
                stimulusMesh.material = tutorialRunner.Red;
                break;
            case "Blue":
                stimulusMesh.material = tutorialRunner.Blue;
                break;
            case "Green":
                stimulusMesh.material = tutorialRunner.Green;
                break;
            default:
                throw new ArgumentOutOfRangeException($"No material defined for {colorString}");
        }

        //Get this trial's value for the Size variable
        float size = (float) Data["Size"];

        //Set the size of Model 
        Transform modelTransform = tutorialRunner.Model.transform;
        modelTransform.localScale = new Vector3(size, size, size);

    }
```

8. Test it again, and you should see the size change as it races through the trials.


# Participant input

Now that we are properly setting up our trials, we need to allow the participants to resize the stimulus to try to match it to the model. Lets allow participants to resize the stimulus using the `w` and `s` keys on the keyboard. This will occur during the `RunMainCoroutine` Method. We want our script to wait until the trial is done, and listen for those particular key presses, adjusting the stimulus’ size accordingly. We’ll end our trial using the spacebar.

First lets implement the functionality to keep waiting until the spacebar key is pressed.
1. Create a bool value called `trialComplete `and set it to false;
2. We want to use a while loop that continues as long as the trial is not complete.
    1. Remember to yield return inside the while loop so it waits to check each frame rather than hanging the program in an infinite loop.
    2. Tip: If you ever get stuck in an infinite loop, press Control-Alt-Delete, open the task manager and close the Unity Editor program.
3. Lets check if the spacebar key is pressed, and if so, set `trialComplete` to true. This will exit the while loop and finish the coroutine, which allows the program to continue.
	 
```csharp
   protected override IEnumerator RunMainCoroutine() {
        Debug.Log("Trial Running!");
        bool trialComplete = false;
        while (!trialComplete) {
            if (Input.GetKeyDown(KeyCode.Space)) {
                trialComplete = true;
            }

            //Remember to yield return!
            yield return null;
        }
    }
```

4. Test out that it works. Unity only detects key presses when the “Game window” is the focus in the editor. So make sure to click on the game window if it’s not picking up your spacebar presses.
5. Let’s listen to the `w`and `s` keys and increase/decrease the size of the stimulus accordingly
    1. Add if statements for the keys. In this instance we want `GetKey` instead of `GetKeyDown` to check if the participant held the key down.
    2. Adjust size of stimulus via its `transform.localScale`.
        1. We’ll create a value to change the speed of resizing so we can adjust it later
        2. We resize it depending on how much time has passed since last frame. This will keep the speed consistent on slower computers.
        3. We’ll make add the size if W is pressed and reduce the size if S is pressed.
        4. Your code should look like this:
 
```csharp
    protected override IEnumerator RunMainCoroutine() {
        Debug.Log("Trial Running!");
        bool trialComplete = false;
        while (!trialComplete) {
            if (Input.GetKeyDown(KeyCode.Space)) {
                trialComplete = true;
            }

            //Define moveSpeed (this should probably be at top of file)
            float moveSpeed = 1;

            //Store the stimulus' transform so we reduce typing (could also be at top)
            Transform stimulusTransform = tutorialRunner.Stimulus.transform;

            //calculate how much to change based on time since last frame and moveSpeed
            float sizeChange = Time.deltaTime * moveSpeed;
            Vector3 changeVector = new Vector3(sizeChange, sizeChange, sizeChange);

            //find the new value for the localScale of the stimulus.
            //Add if W key, subtract if S key
            Vector3 newScale = stimulusTransform.localScale;
            if (Input.GetKey(KeyCode.W)) {
                newScale += changeVector;
            }
            else if (Input.GetKey(KeyCode.S)) {
                newScale -= changeVector;
            }

            //Update the localScale to the new value
            stimulusTransform.localScale = newScale;

            yield return null;
        }
    }
```

6. Test it out. We now have a pretty functional experiment. We can try to match the size of the colored stimulus to the model using the `W` and `S` keys, And when closely matched, we can hit space to move to the next trial. 
Although our trial’s are set up well, we still need to output the participant’s matched size.


# Outputting Data

Outputting data is similar to reading the values. Recall that we created a variable called SelectedSize. We want to output our value into that variable. We do that after the trial is complete, and since writing won’t span more than one frame we will override the `PostMethod()` which gets automatically called at the end of each trial.
1. Override `PostMethod`
2. We need to get and store the size the participant selected.
    1. We can get the stiumulus’ local scale, and read its x value (since y and z will be identical)
3. We write that back to our Data Object:

```csharp
protected override void PostMethod() {
    float selectedSize = tutorialRunner.Stimulus.transform.localScale.x;
    Data["SelectedSize"] = selectedSize;
}
```

4. Run the experiment, and make sure it gets updated in the runner window’s table;

![outputted data](https://github.com/BioMotionLab/ExperimentalFramework/blob/master/Documentation/Tutorials/Images/image032.png)

5. When debug mode is checked, the output is saved in a debug file located in your assets folder:
    1. Assets > BML_Debug > debug.csv.
    2. Open it up and take a look to make sure the output is right.
6. When debug mode is un-checked you can enter in values for the participant variables and save the file to disk for data analysis. Try it out!


# Defining Blocks

Recall that we set up the distance variable as a block variable. We can define block-specific behavior similar to the way defined our `TutorialTrial` class. We create a script that inherits from `Block`. And we can overwrite all the same methods (except for the main coroutine – that’s the trial running).
1. Create a new script, and name it `TutorialBlock`.
2. Open the script.
    1. Delete the start and update methods, and make it inherit from `Block` rather than `MonoBehaviour`.
    2. Remember to use the appropriate namespace.
    3. Fix the error by “implementing missing members”. The constructor will be automatically added.
3. We need to let our experiment runner know that it should use our custom Block rather than the generic one. 
    1. Drag your `TutorialBlock `script into the script references section of your `ExperimentRunner`'s inspector like we did for the `TutorialTrial` script

```csharp
using BML_ExperimentToolkit.Scripts.ExperimentParts;

public class TutorialExperimentRunner : ExperimentRunner
{
    public GameObject Stimulus;
    public GameObject Model;

    public Material Red;
    public Material Blue;
    public Material Green;
}
```

4. Go back to `TutorialBlock `script
5. Override the custom block’s `PreMethod()` to set up the block
    1. We want to read the Distance variable from the `Data` object. 

```csharp
float distance = (float) Data["Distance"];
```

6. Note: A `Block`’s `Data` object only has access to block variables, not variables important only to trials. However, a `Trial` has access to both block and trial variables.
7. We want to move the stimulus to the different distances
    1. We have to first get access to our custom experiment runner as before.
 
```csharp
using BML_ExperimentToolkit.Scripts.ExperimentParts;
using UnityEngine;

public class TutorialBlock : Block
{
    public TutorialBlock(ExperimentRunner runner, DataTable trialTable, DataRow dataRow) 
        : base(runner, trialTable, dataRow) {
    }

    protected override void PreMethod() {
        //Get reference to custom ExperimentRunner
        TutorialExperimentRunner tutorialRunner = (TutorialExperimentRunner)Runner;

        //Get value of distance for this block.
        float distance = (float) Data["Distance"];

        //get position
        Vector3 position = tutorialRunner.Stimulus.transform.localPosition;

        //set z of position to the distance value.
        position.z = distance;

        //update stimulus position to new position
        tutorialRunner.Stimulus.transform.localPosition = position;

    }
}
```

6. Verify that it works! Run the experiment and make sure that the distance changes for each block.


# Moving forward

This tutorial got you started making a functional experiment. You learned how to set up a basic experiment, customize trial and block behavior, and output to a file. Check out the main documentation to learn more about using the more advanced features of the Toolkit.
