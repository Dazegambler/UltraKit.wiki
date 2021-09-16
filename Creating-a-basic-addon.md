**NOTE: DO NOT GET YOUR ULTRAKIT BUILD FROM THE RELEASES PAGE YET! THE TEST BUILD THAT ALLOWS ADDON DEVELOPMENT IS IN THE REPO ITSELF. CLONE THE REPO AND USE THE BUILD FOLDER** 

ULTRAKIT aims to make addon creation as simple as possible. The following instructions detail the process of creating an addon project, with subsequent pages describing how to add custom content to your addon.

## Prerequisites
Creating an addon requires the following:
- Unity 2019.4, and some familiarity with its interface
- Some way of editing lua (Visual Studio Code recommended)
- A build of ULTRAKIT

## Project creation (images needed)
**NOTE:** This process will probably be simplified in future with a template project.
1) Create a new Unity 2019.4 project.
2) In the Assets folder of your project, right click and create a new folder called Assemblies.
3) From the ULTRAKIT release zip, drag the **ULTRAKIT.Data.dll** and **ULTRAKIT.Editor.dll** files into this new Assemblies folder.
4) Going back to the Assets folder, create a new folder which will contain all of your mod content from this point forward.
5) Click on this folder and at the bottom right, click the AssetBundle dropdown. Create a new assetbundle for your mod content.

## Creating a ModData (images needed)
Before we can add content to our addon, we first need to create our AddonData. This asset contains the name, description & other information about the mod that the loader uses.
1) Right click in your previously created content folder > ULTRAKIT > New Addon Data
2) Select this AddonData object and fill all the fields in with the correct information.

And thats it! Your addon is now created and ready to be loaded into the game. Simply select the addon data and press Export Addon, and place the resulting file into the AssetBundles directory of your ULTRAKILL installation.

**NOTE:** You can press the F8 key to reload all AssetBundles while the game is running.