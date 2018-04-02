This is a quick tutorial to set up and get the code running.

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
  * Use the copied URL to create add the remote repository to your repository: ```git remote add [name] [URL]```
* Initialise the submodules in the repository: ```git submodule init```
* Actually set up the submodules: ```git submodule update```
* Initialise the CMSSW environment: ```./utils/init_cmssw.sh```