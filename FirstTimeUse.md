The object recognition process starts with you creating a folder structure for your experiment. Let's assume your experiment folder's name is called "MyExperiment", place all your original image stacks inside the folder "MyExperiment/I/" saved as 3D .tif files (one file per channel). If you have a skeleton created with ImageJ's Simple Neurite Tracer place the .traces file also in this folder.

![](https://lucadellasantina.github.io/ObjectFinder/wiki_images/GUI_new_project.png)

Start Objectfinder and use the main toolbar to perform all the steps of the analysis:
![](https://lucadellasantina.github.io/ObjectFinder/images/Screenshot_toolbar.png)

1. "Select Folder" to choose "MyExperiment" as the current working folder to use for analysis.
1. "Choose Images" to tell ObjectFinder which image contains the structures to recognize. You can also specify a 3D binary mask to limit the search only to the masked region.

![](https://lucadellasantina.github.io/ObjectFinder/images/Screenshot_ImageSelection.png)

1. "Find Objects" to start the automatic search of objects.
1. "Validate objects" to visually inspect and validate objects from noise using the builtin volume inspector.
