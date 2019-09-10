As of version 0.8.0b, you can build your projects as executables. There is an in-game GUI that pops up with settings and a space to enter participant variables. This replaces the experiment runner window, although does not have all the functionality (can't monitor trial number etc).

The UI requires minimum Unity 2019.2.

This UI prefab object is located in the scripts/UI folder, and can be edited from there.

Note that building projects that will be built as .exe is a somewhat different process than just running in the editor. The scripts and folder structure needs to be different since built projects don't have access to the editor. 

Any scripts that reference any aspect of the editor environment will give compile errors when trying to build. Read about runtime vs. editor script assemblies in the unity docs for more info.