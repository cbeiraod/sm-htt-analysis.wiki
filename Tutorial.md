This is a quick tutorial to set up and get the code running.

There are 3 main portions:
* [Setting up the environment](#setting-up-the-environment) - to set up the working environment
* [Usage](#usage) - for details on how to use the framework, after having set up the environment
* [Workflow](#workflow) - for suggestions on how to work with this framework

# Setting up the environment

* Go to the base repository on github and create a fork so you can work unhindered
  * Go to: https://github.com/cbeiraod/sm-htt-analysis
  * Make sure you are logged into your account on github
  * Press the fork button. After a few moments you should have your own fork of the repository
  * Take note of the URL of your fork
* On your working machine, go to the directory where you want to set things up: ```cd [working_directory]```
* Clone your repository into the local directory
  * Go to the URL of your fork (from above)
  * Click on the button labeled "Clone or download"
  * Make sure the pop-up says "Clone with SSH", if it does not, press the link "Use SSH"
  * Copy the URL in the box of the pop-up
  * Use the copied URL to create the local clone in your working directory: ```git clone [URL]```
* You should find a new directory inside your working directory, it should be named sm-htt-analysis. Go into that directory: ```cd sm-htt-analysis```
* Change the repository to the branch with the customisations made so that it would run on the LIP computing resources, the branch is called LIP-Lisbon: ```git checkout -b LIP-Lisbon origin/LIP-Lisbon```
* _**(Optional)**_ In order to synchronise with others, it is useful to add their repositories:
  * Find the repositories you wish to synchronise with (e.g. https://github.com/KIT-CMS/sm-htt-analysis)
  * Go to the page of that repository and press the button labeled "Clone or download"
  * Make sure the pop-up says "Clone with SSH", if it does not, press the link "Use SSH"
  * Copy the URL in the box of the pop-up
  * Choose a name to identify this remote repository
  * Use the copied URL to add the remote repository to your repository: ```git remote add [name] [URL]```
* Initialise the submodules in the repository: ```git submodule init```
* Actually set up the submodules: ```git submodule update```
* Initialise the CMSSW environment: ```./utils/init_cmssw.sh```

You should no longer need to go through the steps above unless you decide at a later date to add new remote repositories (note: perform only the relevant steps under the optional bullet) or set up a new working directory.

# Usage

### Samples

In order to find the sample ntuples, the framework uses environment variables. These are set up in the file _utils/setup_samples.sh_, if the nTuples ever change, change this file accordingly.

* ARTUS_OUTPUTS - The directory where the input nTuples are located
* ARTUS_FRIENDS_ET - The directory where the friend tree with the NN response for the et channel is located
* ARTUS_FRIENDS_MT - The directory where the friend tree with the NN response for the mt channel is located
* ARTUS_FRIENDS_TT - The directory where the friend tree with the NN response for the tt channel is located
* KAPPA_DATABASE - A JSON file describing all the samples

### Set-up

This framework uses a neural network to classify the events into categories. In order to train a neural network a training dataset and a testing dataset are needed. This framework performs the further optimisation of training two neural networks, the first with the datasets in the roles as described and the second one with the roles reversed. In this way, the full dataset will be available at the final analysis level.

There is already a base training and application step provided (note the directories defined in the _utils/setup_samples.sh_ file). Consequently, if the objective is to only run the analysis, you can skip to the step named [Analysis](#analysis)

The splitting into the two datasets is done according to the event number and must be done before any further processing can happen. Run the following script in order to perform the splitting:

```sh
./ml/create_training_dataset.sh [CHANNEL]
```

Where ```[CHANNEL]``` is which channel to process. Remember that there are 3 channels at the moment: `tt`, `mt` and `et`. In general, you will want to run all channels, since you will be running a full analysis, but for specific studies, you may want to run only a specific channel.

In order to see the specifics of the splitting, please see the script. The outputs are kept under the ml directory, in subdirectories named after the respective channel.

### Training

For training the neural networks, simply run the script:

```sh
./ml/run_training.sh [CHANNEL]
```

Where ```[CHANNEL]``` is which channel to process. Remember that there are 3 channels at the moment: `tt`, `mt` and `et`.

The training parameters are configured in a couple of places:
* the code, which you can go and see in the above script;
* the YAML configuration file which you can find at _ml/[CHANNEL]_training_config.yaml_

The code and YAML file are well commented. An important parameter in the YAML file, not well described is the model.name, which corresponds to the name of the neural network model in the code.

### Application

In the application step, the previously trained neural network is applied to the input nTuples, producing the friend nTuples with the neural network response. The first step is to edit the configuration file, it is a YAML file and can be found at _ml/[CHANNEL]_keras_application_config.yaml_

The most important option in the configuration file is the output directory. Make sure it is a place where you have write access to and that, in case you want to save a previous output, that it is not overwriting anything. If you change the output directory, make sure you change it in the sample setup script (_utils/setup_samples.sh_) too, or else the subsequent steps will use the old training and not the new one.

## Analysis

The actual analysis portion, where the final result is calculated, consists of several steps. However, it is possible to run all steps with a single script:

```sh
./run_analysis.sh [CHANNELS]
```

Where ```[CHANNELS]``` is a list of which channels to process (separated by spaces). Remember that there are 3 channels at the moment: `tt`, `mt` and `et`. Note that this is the only script, of the ones described, where it is possible to pass more than one channel.

The script will proceed to produce the shapes, place them into a datacard, use the datacard to produce several statistical inferences and produce the prefit and postfit plots. The plots are placed under the directory called _plots_, The significance of the result can be found in the _significance.log_ file and the signal strength in the _signal_strength.log_ file. Additional root files named _datacard_shapes*.root_ will have the shapes. The file _diff_nuisances.html_ will have the nuisance parameters and their prefit/postfit comparison.

# Workflow