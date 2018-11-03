This tutorial will present the protocol for converting a Legacy Component to the new component structure shown in [Project Directory Structure](https://github.com/plets-x1/plets-x1/wiki/Project-Directory-Structure). It will be illustrated by the conversion of a real component, Plets.MTM.MTMScriptGenerator.

The majority of the components have already been cleaned up, and will look somewhat like [Plets.MTM.MTMScriptGenerator](https://github.com/plets-x1/plets-x1/tree/master/Docs/Tutorial%20docs/Plets.MTM.MTMScriptGenerator) used to look (the old format is still kept in the tutorial docs folder):

![overall structure](https://github.com/plets-x1/plets-x1/blob/master/Docs/Tutorial%20docs/Capture.PNG)

![properties folder](https://github.com/plets-x1/plets-x1/blob/master/Docs/Tutorial%20docs/Capture2.PNG)

First, we must identify this component's role and name. Luckily, this component's name is prominent and its role is clearly Script Generation. In some components, things may not be so simple, as their role may be unclear or there may even be more than one role being performed by a single component. We'll go into that later.

Since we know what the name and role, we can create a new repository to hold it called [Name][Role]. In this case, MTMScriptGenerator will be fine.

![repository creation](https://github.com/plets-x1/plets-x1/blob/master/Docs/Tutorial%20docs/Capture3.PNG)

Make sure that the repository is set to public and that you initialize it with a Readme file (to make things easier). Clone this repository and transfer all the files from Plets.MTM.MTMScriptGenerator to the new repository folder. Now, create a Source folder to hold all of the *.cs files. Feel free to create any subfolders inside of Source if the number of *.cs files is very high, or if you feel that they can be better organized.

Now, cut all source files into that folder. This includes the assembly.cs file that can be sometimes be found in the Properties folder. All of the code files are now properly in their place. If there are any non-code files that need to be kept, create a Resources folder and place them there.

Finally, you will need to edit the .csproj file to work with the new directory structure. This is easy, just copy the template file [projectFile.csproj](https://github.com/plets-x1/plets-x1/tree/master/Docs/Templates/projectFile.csproj) and make the necessary modifications.

Now that the new component repository is finished, push it to Github. If you have administrator permissions, make sure to add this component as a submodule to the appropriate folder of [plets-x1](https://github.com/plets-x1/plets-x1). Otherwise, just let an administrator know that you're done with that component. Make sure to send the administrator the name of the component and its role, so they know where to put it.

### Administrator Instructions

If you are an administrator, this is how you will go about adding the submodule. First, clone if necessary and execute a recursive pull on the plets-x1 repository:

```
git clone --recursive https://github.com/plets-x1/plets-x1
git pull --recurse-submodules
```

Now, switch to the appropriate directory for the new component's role and add the submodule. In this case, the role is Script Generator, so the appropriate directory is plets-x1/Components/Blocks/ScriptGenerators. Make sure to also remove the folder for the old component from the _legacy directory, so that others won't redo your work by mistake. If we ever need it again, Github will have it in the version control, so don't be afraid to delete it.

```
cd Components/Blocks/ScriptGenerators
git submodule add -b master https://github.com/plets-x1/MTMScriptGenerator
```

Now, all you have to do is push the repository. This SHOULD work from anywhere inside the repository, but just to be safe, make sure to do it from the root directory.

```
cd ../../..
git add --all
git commit -a -m "[Commit message]"
git push
```