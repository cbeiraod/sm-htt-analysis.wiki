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
* the YAML configuration file which you can find at *ml/[CHANNEL]_training_config.yaml*

The code and YAML file are well commented. An important parameter in the YAML file, not well described is the model.name, which corresponds to the name of the neural network model in the code.

### Application

In the application step, the previously trained neural network is applied to the input nTuples, producing the friend nTuples with the neural network response. The first step is to edit the configuration file, it is a YAML file and can be found at *ml/[CHANNEL]_keras_application_config.yaml*

The most important option in the configuration file is the output directory. Make sure it is a place where you have write access to and that, in case you want to save a previous output, that it is not overwriting anything. If you change the output directory, make sure you change it in the sample setup script (_utils/setup_samples.sh_) too, or else the subsequent steps will use the old application of the training and not the new one.

Once the configuration has been checked, you can run the actual application with the script:

```sh
./ml/run_application.sh [CHANNEL]
```

Where ```[CHANNEL]``` is which channel to process. Remember that there are 3 channels at the moment: `tt`, `mt` and `et`.

## Analysis

The actual analysis portion, where the final result is calculated, consists of several steps. However, it is possible to run all steps with a single script:

```sh
./run_analysis.sh [CHANNELS]
```

Where ```[CHANNELS]``` is a list of which channels to process (separated by spaces). Remember that there are 3 channels at the moment: `tt`, `mt` and `et`. Note that this is the only script, of the ones described, where it is possible to pass more than one channel.

The script will proceed to produce the shapes, place them into a datacard, use the datacard to produce several statistical inferences and produce the prefit and postfit plots. The plots are placed under the directory called _plots_, The significance of the result can be found in the _significance.log_ file and the signal strength in the _signal_strength.log_ file. Additional root files named _datacard_shapes*.root_ will have the shapes. The file _diff_nuisances.html_ will have the nuisance parameters and their prefit/postfit comparison.

# Workflow

The overall organisation of the code is that for each *.py file that does some actual work, that there is an associated *.sh file which is the one called to run the *.py file and sets up the environment as well as shows an example on how to run the script. All of the above examples follow this trend. As a result, for finding out more details of what the code is doing, the typical procedure should be to check the associated *.py file.

**Do** commit frequently, but try to keep the repository in a working state. Like this if someone picks up in the middle, they will still be able to run things. Committing the changes will not automatically push them to the remote repository (this is not SVN), remember to push the commits every now and then to your remote repository: ```git push```

**Do not** perform commits where the commit message is a timestamp. Git already automatically adds a timestamp with more precision than you would by hand. The commit messages are intended to give a description of what the commit is doing, or at least trying to do. Try running the command ```git log```, you will see a list of the commits, the associated messages and the automatic timestamps.

We are working together with others, so it is important to keep up to date with the changes. This topic can be quite complex. In essence, it should only be needed to run the command ```git pull [name] [branch]```. Where `[name]` is the name you gave to the remote repository (see the optional section of [Setting up the environment](#setting-up-the-environment)) and `[branch]` is from which branch you want to pull from. This should cover most of the situations, the problem is when there are conflicts, which **will happen** since we have some customisations intended to be used only on the LIP infrastructure. For most conflicts, it is only a question of finding the affected file or files, solving the conflict by hand and then performing ```git add [file]``` for each of the affected files. At this point the conflict will be resolved and one can perform ```git commit```. However, there is one situation where the above workflow will not work. This repository is using submodules and if the conflict happens with a submodule, it will require more work to solve. If this does happen, it will only happen with the shape-producer submodule, since this is the only one that has customisations specific to the LIP infrastructure at the moment. In order to handle this situation, the following procedure is needed:
* After the pull request to merge the remote repository branch with yours, revert the local submodule to the one from before the merge: ```git reset HEAD shape-producer```
* Resolve any other conflicts and commit: ```git commit```
* Make a fork of the base repository of the shape-producer (https://github.com/cbeiraod/htt-shape-producer)
* Make the local submodule point to your fork (edit the _.gitmodules_ file and _.git/config_ file, but **do not commit them**)
* Make sure the local submodule is indeed pointing to the correct place:
  * ```git submodule sync```
  * ```rm -Rf shape-producer```
  * ```git submodule update```
  * ```cd shape-producer; git remote -v; cd -```
* Go into the submodule (```cd shape-producer```), add the remote repository (e.g. https://github.com/KIT-CMS/shape-producer), perform a merge with this repository and resolve any conflicts
* Push the changes to your remote repository and make a pull request against the base repository (https://github.com/cbeiraod/htt-shape-producer)
* Return to the base project: ```cd -```
* Commit the updated submodule: ```git commit shape-producer```
* You should now be done with the merge

Given all the possible difficulties above, if a change is not specific to LIP it is always preferable to put the change on the master branch and share it with others. This will lead to less maintenance problems down the line. If such a change is to be performed, the following workflow should be used:
* Change to the master branch: ```git checkout master```
* Make sure that the submodules are synchronised: ```git submodule sync```
* Update the submodules: ```git submodule update```
* Merge any outstanding changes: ```git pull [name] [branch]``` (There shouldn't be any conflicts, but if there are any, solve them and commit)
* Make sure that the submodules are synchronised: ```git submodule sync```
* Update the submodules: ```git submodule update```
* Make the desired changes to the files
* Commit the changes and push to your remote repository
* Make a pull request from your remote repository to the common one (you might need to come back to the master branch and make some fixes in order for the pull request to be accepted. Remember to commit and push)
* Return to the branch with the LIP customisations: ```git checkout LIP-Lisbon```
* Make sure that the submodules are synchronised: ```git submodule sync```
* Update the submodules: ```git submodule update```
* Update the LIP branch to have the changes you just made to the master branch: ```git checkout . master```
* You will likely have conflicts here, solve them and commit
* Make sure that the submodules are synchronised: ```git submodule sync```
* Update the submodules: ```git submodule update```

