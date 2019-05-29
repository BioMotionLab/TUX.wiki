
#### My `MonoBehaviour` script is not showing up in the inspector.
* Make sure the Class name matches the Filename exactly. `MonoBehaviour`s require this.

#### My custom `ExperimentRunner` script is not showing up in the inspector. Or I can’t drag it to a `GameObject` in the scene
* Make sure the class name matches the filename exactly. `MonoBehaviour`s require this.
* Make sure there are not syntax errors in any code in your project. One error will prevent unity from dragging `MonoBehaviour`s to objects.

#### I'm getting compile errors
* Make sure your project settings are set up for API Compatibility Level is set to .Net 4.x. (Edit > Project Settings > Player > Other Settings)
