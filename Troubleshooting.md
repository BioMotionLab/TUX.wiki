
#### My `MonoBehaviour` script is not showing up in the inspector.
* Make sure the Class name matches the Filename exactly. `MonoBehaviour`s require this.

#### My custom `ExperimentRunner` script is not showing up in the inspector. Or I can’t drag it to a `GameObject` in the scene
* Make sure the class name matches the filename exactly. `MonoBehaviour`s require this.
* Make sure there are not syntax errors in any code in your project. One error will prevent unity from dragging `MonoBehaviour`s to objects.

#### My Experiment runs, but doesn't seem to call my custom `Block` or `Trial` scripts
* Make sure in your custom ExperimentRunner class that you've defined the TrialType and BlockType properly

```csharp
public override Type TrialType => typeof(MyCustomTrialScript);
public override Type BlockType => typeof(MyCustomBlockScript)
```

#### I'm getting compile errors
* Make sure your project settings are set up for API Compatibility Level is set to .Net 4.x. (Edit > Project Settings > Player > Other Settings)

#### I'm getting argument exceptions about columns missing
* Make sure you've spelled your variables and your access correctly. These errors are usually due to mismatch between the spelling of a variable in your Variable Config file vs Trial code. For example if you spelled your variable "Color" but accessed it using `Data["Colour"]`, you will get an `ArgumentException`.

#### How can I access the current trial or block index, or the total number of trials?
* The toolkit is designed specifically so that you don't have to ever worry about this. 
* If you find yourself wanting to use these numbers, it's probably a sign that you aren't designing things simply.
* One example: "I want to show instructions after every repetition through the trials, and there are 8 trials, so I need to know the index so I can show instructions on the right trial."
    * Solution: Create a block variable such that each block contains the 8 trials, and show instructions at the start of every block.

