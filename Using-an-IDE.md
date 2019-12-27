All Python scripts that you will write while using Ms3 will be plain text files.  These can be created and edited with almost any plain text editor, such as Notepad or [Notepad++](https://notepad-plus-plus.org/).  While this is perfectly acceptable, some users may wish to harness the power of an IDE to assist with the writing of scripts.  Ms3 is only designed and tested to work with [Eclipse](https://www.eclipse.org/) and the [PyDev](http://www.pydev.org/) plugin, but other IDE's can be configured to work as well. 

This page will not talk about setting up Eclipse. Once Eclipse is installed you can install PyDev by following the instructions [here](http://www.pydev.org/manual_101_install.html).

Once both are set up, open up Eclipse and select a new workspace.  This should be the ms3 folder in your `.minecraft` directory.  On my computer, the path is this, `C:\Users\codeshaper\AppData\Roaming\.minecraft\ms3`.  Once you have opened this new workspace, create a new PyDev Project.  The only field you need to change is the Project name at the top, set this to `scripts`.  Then click Finish.  On the Package Explorer on the right you will now see your scripts, including the examples folder, assuming you downloaded that. 

If you open up `helloWorld.py` you will see the first line, the import statement, is underlined in red.  This is because PyDev doesn't know where to look for the Ms3 API.  We will fix that.  Right click on the project folder at the top of the Package Exploder tab and select Properties.  On the list on the left, select PyDev- PYTHONPATH.  Click on the External Libraries tab and then using the button on the right, Add Source Folder, we will add the API folder.  Navigate to the `\ms3` folder in you `.minecraft` directory and select the folder starting with `api-`.  If you have had multiple versions of Ms3, there may be multiple api folder.  Select the most recent version.  See **this** page on updating Ms3 for more on why there may be multiple folder.  Once the api folder is selected, click OK and then Apply and Close.  The error should be fixed. 

While learning the Ms3 API, it can be helpful to use auto complete.  Python is a dynamically typed language, meaning your IDE doesn't know what type variables are.  This means your IDE will have trouble giving you auto complete options.  We can help PyDev out by telling it the type of your variable by using special lines of code. 

If Looking at the first line in the execute function of `helloWorld.py`, you will see the lines, 
```
assert isinstance(world, ms3.world.World)
assert isinstance(sender, ms3.executor.Executor)
```
We will examine the first, but the principles are the same for both. 

This line tells PyDev that the local variable, or function parameter, world, is of type `ms3.world.World` (this is a class).  If you go further down the method and type `world.` You will be prompted with a box showing several functions that an instance of type `world` will have.  Strangely enough, this assert line can be anywhere in the scope, before or after, for it to work.  The advantage of this method, compared to the next one, is the assert lines will report the error in the event of a variable not being the right type, instead of getting an error later down the road.  The downside is if the variable is None, the assertion will fail, resulting in a `AssertionError` exception thrown.  Imagine a situation where a function returns a value, like the `getHeldStack()` from the `player` class, where this value could be an instance of `itemStack`, or it could be null.  Following this call with a assertion would cause an exception if the Player isn't holding an item.  This is hardly a desired effect. The next option for type hinting address this problem.

PyDev also supports the Sphinx and EpyDoc format.  We can change the two assert statements to, 
```
':type world: ms3.world.World'
':type sender: ms3.executor.Executor'
```
And get the same effect by using Epydoc.  See [this](http://www.pydev.org/manual_adv_type_hints.html) page for complete examples on type hinting in PyDev. 