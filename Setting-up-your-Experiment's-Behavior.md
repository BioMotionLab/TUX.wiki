# Interfacing the experiment with your unity scene

## Experiment Runner

The `ExperimentRunner` `MonoBehaviour` Script is the main connection point between the experimental system and your unity scene. This script interfaces with the Experiment Runner GUI to control and set up your experiment.
`ExperimentRunner` is an abstract class, meaning you need to create your own unique version of it for each experiment. To create a custom `ExperimentRunner` script, create a new C# script, and have it inherit from `ExperimentRunner` rather than `MonoBehaviour`. You will be prompted by visual studio to import the proper namespace.

Now, within this script you can declare public fields for any references to other unity objects in your scene that may be required. 

The `ExperimentRunner` also needs a reference to a variable configuration file (see above). Drag one into the appropriate field in the inspector.

# Defining parts of your experiment (`Experiment`, `Block`, `Trials`)

The experiment is separated into several parts that are nested together

The `ExperimentPart` type has three subtypes:
* `Experiment` (usually only one)
    * Creates and runs all blocks
* `Block`
    * Creates and runs trials in block
* `Trial`
    * Runs main logic of experiment (stimulus presentation, data collection, etc.)

These parts come pre-defined with all the behavior you need to run a simple experiment. The only undefined behavior is what happens during a trial. At the bare minimum you need to create a custom `Trial` script to define its behavior.

When you customize behavior for your `Experiment`, `Block`, `Trial` (required) scripts, you need to tell the `ExperimentRunner` to point to those scripts rather than the default. You tell the `ExperimentRunner` about your custom `ExperimentPart`s using the following procedure:
Inside your custom `ExperimentRunner` script:
```csharp
public override Type TrialType => typeof(YourCustomTrialScript);
public override Type BlockType => typeof(YourCustomBlockScript);
public override Type ExperimentType => typeof(YourCustomExperimentScript);
```
Doing this will allow you to define custom behavior in the trials, blocks, and experiments that are automatically created for you by the framework. 

To define custom behavior inside your custom `ExperimentPart`s, the framework automatically calls several methods that you can override to implement your own behavior. 

In call order:

`PreMethod()` – Called at the start of the part, useful for setting simpler things up, presenting instructions, calibration etc. Such setup should be done in a single frame.

`PreCoroutine()` – Called after `PreMethod()`, useful for setup that spans more than one frame. For example, displaying instructions to the participant for 5 seconds, or until a key is pressed.

`MainCoroutine()` – The “business” code of the `ExperimentPart`. For trials this is where the main part of the `Trial` should be coded (participant responses, any variable setup). This method can only be overwritten within `Trial`s. This is because in `Block`s and `Experiment`s, the main method is to pass control to other `ExperimentPart`s (i.e. an `Experiment` runs its blocks, a `Block` runs its trials). 

`PostCoroutine()` – Called after `MainCoroutine()`, useful for cleanup that spans more than one frame.

`PostMethod()` – Called after `PostCoroutine()`, useful for cleanup that takes places within a single frame. Useful for writing output data.

To learn more about Coroutines, see the following page on Coroutines.

For example:
```csharp
using BML_ExperimentToolkit.Scripts.ExperimentParts;

public class MyTrial : Trial {  
    protected override IEnumerator PreCoroutine() {  
        //Your code here that might last for more than one frame 
        yield return null;  
    }  

    protected override IEnumerator MainCoroutine() {  
        //Main Trial Code that can last for more than one frame 
        yield return null;  
    }  

    protected override IEnumerator PostMethod() {  
        //Your code here  
        //No yield return needed here  
    }  
}  
```


# Accessing other `GameObjects` from within your experiment code

To access other objects in your unity scene within your custom scripts, you must access the Runner object that is stored in every `ExperimentPart`. However, the stored Runner is a generic `ExperimentRunner`, not your custom type. Therefore you must cast it to your custom type to access any objects or variables stored within. Like so:

```csharp

YourCustomRunnerType customRunnerType;

protected override PreMethod() {
    customRunnerType = (YourCustomRunnerType)Runner;

    // Now Access something referenced in your ExperimentRunner script using
    GameObject referencedObject = customRunnerType.someGameObjectStoredThere;
}
```