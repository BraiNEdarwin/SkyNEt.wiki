In this page, we describe how to use the template to train a NN.
For feedback and questions, please contact h.ruiz@utwente.nl

# What you need 
You can find everything needed to train your neural network (NN) in the Nets module (see [here](https://github.com/BraiNEdarwin/SkyNEt/wiki/Nets-module)). However, you need pytorch installed in your working environment. If you followed the instructions on the README you should be good to go.
In the modules directory of your repo, you should find a script called TrainingNN_template. Please make a copy of this file on your branch, under your working directory and rename it properly. Then, you can modify the template to suit your experiments.
# How to modify the template
If you do not want to do anything experimental but just train a NN with data collected from a device follow the steps below:
LOAD DATA: you just have to define the main directory, the directory where the data is saved. NOTE: make sure the data has the [correct format](https://github.com/BraiNEdarwin/SkyNEt/wiki/Nets-module#dataloader)! 

The first function call loads the data. Here you can choose if you want to use the full data for training and validation, or if you want to save some (default 10%) data for testing.

DEFINE NN and RUN: this section initializes the NN and calls the training method. Empirically, all default hyper-parameters work best. Nevertheless, you can modify them accordingly to your necessities. They should be self-explanatory.
NOTE: the default class is predNNet but if for any reason you prefer to use staNNet, you have to modify the definition of the net object and do not forget to import staNNet.

SAVE: in this section you can save the NN and other arrays you need. The NN is saved in a .pt file. Make sure you modify the name of the pt file accordingly. Later  you can load the NN with staNNet or predNNet: net = predNNet(path-to-ptfile). 

That is all for training. Easy! right? However, do not forget to evaluate your model with unseen data, i.e. test data. The following sections of the script make a basic check and plots to visualize the generalization/test error. This also shows us how to load the NN.

LOAD NN & TEST: first, we load the NN simply by passing a string with the path to the pt file. We then get the data with the gtd function imported from Nets.DataHandler and evaluate the inputs to the network with its method outputs. Remember that the test data was partitioned from the training batch and saved to test_data_from_trainbatch.npz, so you do not have to change the name of the file if you set the test_set flag of the data loader dl to True. 
Then, we plot... that's it. 

# Few tips and tricks
1. If you have enough data--i.e. >1 million samples--you can leave some for the test set. However, previous iterations show that in order to ensure a proper evaluation of the generalization of the NN, it is recommended to sample data with a completely different grid than the one used to acquire the training data.
2. Although empirically the values of the hyper-parameters work well, play around with these parameters to have a feeling of how training depends on them. I would start with the learning_rate, nr_epochs and batch_size. This would give you an idea of how these parameters interact with each other. Do you see something interesting? I'd like to know, so feel free to send me an email.
3. As you might know, there are probably several local minima. You can check this by making several runs of the NN with the variable runs. This should start a NN every time and train it. You might see different minima depending on initialization of the weights. How many do you find? Does the quality of the solutions differ significantly between them?