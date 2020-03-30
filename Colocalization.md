ObjectFinder allows you to perform colocalization analysis on any detected set of objects.

![](https://lucadellasantina.github.io/ObjectFinder/wiki_images/GUI_colocalize_mask.png)

**Manual Colocalization analysis**

1. From the list to the left, select a set of objects to colocalize
1. From the list to the right, select 1 or 2 image stacks to colocalize objects with
1. Press "Colocalize 1 channel" or "Colocalize 2 channels" button to start manual colocalization

**Automated colocalization analysis against a binary mask**

1. From the list to the left, select a set of objects to colocalize
1. From the list to the right, select a binary mask to colocalize objects with.
1. Choose an overlap threshold to consider objects colocalized, either a fixed amount of voxel overlap or a constant fraction of the reference object's volume. 
1. Press "Colocalize Binary Mask"

**Automated colocalization analysis against another set of objects**

![](https://lucadellasantina.github.io/ObjectFinder/wiki_images/GUI_colocalize_objects.png)

1. From 2 sets of objects from the list to the left, the first set of objects selected will be the reference objects.
1. Choose an overlap threshold to consider objects colocalized, either a fixed amount of voxel overlap or a constant fraction of the reference object's volume. 
1. Press "Nearest Neighbors"

Once the colocalization analysis is done, a new item will be added to the list of processed channels.
Optionally, you can check the box "Save colocalized as a new set of objects" to create a new set of objects in which validad objects are only the ones colocalized.

**Colocalization statistics and manual verification**

Select a colocalization analysis from the processed channels list to display its info and colocalization rate, in case two channels were colocalized with the objects, a double-colocalization rate will be displayed.

You can manually verify colocalized and double-colocalized objects by pressing the correspondent buttons, you'll be asked to validate manually the co-localization status those objects.