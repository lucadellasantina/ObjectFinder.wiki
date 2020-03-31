**Detect objects tab contains the main function of ObjectFinder.** 

![](https://lucadellasantina.github.io/ObjectFinder/wiki_images/GUI_detect.png)

The main toolbar allows the user to:

** 1. Create New Project:**
Select the Location, the Images and Masks to be analysed for a new project.
 
** 1. Open Project:**
Select an experiment folder to perform the analysis.
Valid folders must contain a subfolder called "I" in which all the image stacks will be stored.
Valid volume stacks are 8-bit .tif image files.

** 1. Choose settings:**
Respond a few questions about the images to be analyzed for ObjectFinder to determine the best settings for it.

** 1. Detect Objects:**
This is the main function of ObjectFinder, candidate objects will be searched within the present image volume according to the settings below using the masks and skeletons selected.

** 1. Validate Objects:**
It opens the Sliced Volume Inspector to validate the detected objects of an image. The validation may be done manually selecting each object or many objects at the same time by encircling them using the lasso tool.
Additionally, two filters may be added to exclude objects by Score/Volume/Brightness/Roundness/Major Axis Length/Z position.
Validation changes may be saved onto the current set of objects or onto a new set.

1. Choose image
Select among the ones saved within the "I" folder which one is the volume stack containing the objects to detect.
Additionally, the user may specify another channel as binary mask to restrict search operations.
Voxel resolution is automatically loaded from the .tif file. In case it is incorrect, users may change these values manually.




1. Validate Objects  
Once found candidate objects, the user is asked to validate them using one of these approaches:
* Volume Inspector: inspect visually the 3D volume and validate objects either manually or by defining thresholds of the objects properties (e.g. Volume, Score, Average Intensity etc...)
* Bitplane Imaris: inspect visually objects by rendering them within Imaris, validate objects either manually by interacting with them or by defining filters in Imaris of the objects properties (e.g. Volume, Score, Avg Intensity etc...)
* Neural Net: automatically validate objects using a deep-learning classifier trained by the user

**Detection Settings:**

* Objects diameter range: minimum and maximum allowed object diameter within the image volume
* Method: Iterative thresholding is the most accurate algorithm, Local thresholding is less accurate but faster. Use the latter only if expecting to detect trillion of objects.
* Watershed: Split candidate objects with multiple intensity peak as individual objects using watershed segmentation
* Block search: Search the entire volume by splitting into smaller sub-volumes. This option allows calculation of local background level when enabled, as opposed to calculating a single background level for the entire image volume.
* Sphericity: Calculate shape properties of objects such as oblongness and major axis length
* Minimum intensity: number of times above background level upon which to detect candidate objects
* Start at a custom time: When enabled, delays the execution of find objects to the specified time of the day.
* Filter objects on a single Z plane: remove all candidate objects that are spanning only across a single Z plane
* Filter objects on the mask's edge: remove all candidate objects that are touching the edge of the search mask
* Filter objects with unstable centroids: remove objects if their center of mass is not stable along Z
