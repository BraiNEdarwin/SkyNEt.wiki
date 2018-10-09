In this page, we describe the Nets module containing following scripts for the neural network (NN):
1. DataHandler: load and pre-process data for training/using the NN
2. staNNet: a class with the basic structure to define, train and load a standard NN
3. predNNet: a child of staNNet with extra methods to train the control voltages by gradient descent (GD)

Note: This page must be seen as work in progress. If something is unclear or you have comments/feedback, please send an email to me (h.ruiz@utwente.nl). I will appreciate it.

# DataHandler
DataHandler contains functions to pre-process and load the data needed for the neural net training:
    1. DataLoader(data_dir, file_name, **kwargs)
    2. GetData(dir_file, syst = 'cuda')
    3. PrepData(main_dir, list_dirs, threshold = 1000)
More information about these functions can be found in their docstrings. Here we give a more general description.
## DataLoader
The DataLoader loads and defines data structures suitable for use with the NN. It returns two objects,  
`data, noise = [(x_train,y_train),(x_val,y_val)], baseline_var`  
The first is a list of two tuples, each containing training and validation sets with inputs x and targets y. The x's and y's are torch variables that must be passed to the NN to define it (see below).
The second output `baseline_var` is a (very!) rough estimate of the noise in the system by computing the variance of the device output conditioned on the inputs and averaging over all of them. It is meant as a guiding measure that is probably underestimating the noise.
NOTE: there is a kwarg `test_set = False` that controls the partition of the data. If `True`, then 10% of the data (default) will be partitioned for a test set and will be saved as test_data_from_trainbatch.npz.
## GetData
If you want to load data that you can use with the NN, for instance if you already trained it and want to asses its generalization performance, then GetData is the function you need. It is basically a wraper to convert numpy arrays into torch variables with the correct data type for the NN.
The function assumes that the data loaded is a npz file with keys 'inputs' and 'outputs'.
## PrepData
This is the first function you want to apply to a newly acquired data batch. 