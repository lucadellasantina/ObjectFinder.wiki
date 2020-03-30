ObjectFinder allows you to train a custom deep-learning neural network model in order to automate the process of object validation.

![](https://lucadellasantina.github.io/ObjectFinder/wiki_images/GUI_neuralnet.png)

In order to do so, you need first to create a training dataset with previously analysed experiments, in which the validity of objects was carefully evaluated by an expert.

**Training a custom deep-learning neural network**

1. Select the "Neural Net" tab
1. Add to the list of training dataset all the analysed experimends you want to use to train the network using the "+" button.
1. Choose training settings
1. Choose the network model among the available ones
1. Press "Generate Training Dataset" to generate images that will be used to train the neural network, please make sure you have enough space in the disk drive of the training folder.
1. Press "Train Neural Network" to start the training, a dialog with progress of the training and statistics about accuracy and loss of the network will be displayed

**Validate objects using a trained neural network**
1. Select the "Detect" tab
1. Under validation settings, select "Neural Net" as validation tool
1. Select desired neural network model among the ones trained available in the "Neural Net" drop-down box
1. Press "Validate Objects"

Important notes:

* Training a neural network requires a video card supporting CUDA architecture and the Deep Learning Toolbox
* Support for the Network model you want to use for training needs to be installed using MATLAB's AddOn manager, for example to install support for AlexNet models, start the AddOn manager and search for "AlexNet network model" and install that particular addon. This is a one-time operation.