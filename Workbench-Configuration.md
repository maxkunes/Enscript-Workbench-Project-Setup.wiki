1. Open workbench through the DayZ tools launcher. This can be found in the _Tools_ section of steam. Refer to the image below.
* ![DayZ Tools Steam](https://i.imgur.com/tVdZVgz.png)
2. Once in workbench, go to Workbench -> Options
* ![Workbench Options](https://i.imgur.com/yspIfWm.png)
3. Proceed to set the _Source Data Directory_ to your _Workbench Source Directory_. For me this would be the _E:\Dayz Project Folder_ folder.
4. Close WorkBench
5. Open the _WorkBench Project File_ with a good text editor. Visual Studio Code or Sublime work well for this. You should see an array of ScriptModules, this is all we care about in this file. Script modules refer to **unpacked mod folders**. Usually a script module would point to the part of the mod which should be compiled by that ScriptModule. IE your _3_Game_ mod folder should be pointed towards inside of the _ScriptModulePathClass_ that has the name "game". Unpacked mod folders do **not** have an addons directory. Below shows the type of folder structure we will be using on this tutorial for unpacked mods. In this example below, BetterGroups would be the name of the unpacked mod folder.
* ![Unpacked Mod Folder Structure](https://i.imgur.com/fKHRhUW.png)
6. The paths inside the ScriptModulePathClass.Paths array are relative to seemingly two things at this point, one being the _Workbench Source Directory_ we established before aswell as the DayZ directory. For now all you need to worry about is having the path relative to the _Workbench Source Directory_, we will symlink later to fulfill the other requirement.
7. Now you would want to update each ScriptModulePathClass for each script module your mod uses. In this case we will use game, world and mission. Look below for an example. **Note that these arrays do not have a comma after each item.**
* ![Example ScriptModulePathClass](https://i.imgur.com/7v3NhQw.png)
8. After all that is done, when opening workbench again, if you recieve an error on startup, it likely means your relative paths are invalid. When it opens, the resource browser will show you the SourceData directory your set up before. This should look as though you are inside of the _Workbench Source Directory_.
* ![Resource Browser](https://i.imgur.com/QM0ufOp.png)
9. Now, on the WorkBench title bar, go to Editor -> Script Editor to open the Script Editor IDE. This is where you are able to edit script files aswell as debug them.
10. On the left hand side, you will see any script modules it has loaded. By default it loads usually all of them but they are empty. Any paths that are correctly setup in the _WorkBench Project File_ will show in the respective module here.
* ![Projects](https://i.imgur.com/Hqs7Dd2.png)
11. Pressing F7 on your keyboard right now or Edit -> Compile Scripts will attempt to compile the scripts you have included from the _WorkBench Project File_. **Note any dependencies of your mod must be included in the _WorkBench Project File_ but we can be more loose on their placement. Aslong as they are in the _Workbench Source Directory_ and their PBO has been unpacked, it will find those files. If you want to debug any dependencies, they will have to be formatted exactly as we are formatting our mod.**
12. The only real use of compiling your mod at the moment is to check for syntax errors without starting up the game or server. You do not have to compile your mod. 
