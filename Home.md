# INSTRUCTIONS

## Setting up:
* The code needs to be run on SLC6 machines!


#### Git setup:
* Developers, please create your personal fork of the repository before proceeding! See instructions below.
* Keep in mind the following:
  1. You should setup an ssh key on any computer that you are running on: <br />
    <https://github.com/settings/ssh>



#### Git stuff for developers:
1. Setting up the repository in your area
   * If you at any point plan to upload code to the repository, create your own fork
of the HGCAL_LDMX package. To do this, go to 
<https://github.com/HGCAL_LDMX> and click on the "Fork" button on the 
upper right. You'll find your fork at `https://github.com/<username>/HGCAL_LDMX`. 
You should already have a github account and have git set up correctly.
   * Check your git configuration:  <br />
     `git config --list`
   * Checkout your fork of the HGCAL_LDMX package:  <br />
     `git clone https://github.com/<username>/HGCAL_LDMX.git .`
   * Add alias for "remote" repository url and check:  <br />
     `git remote add upstream https://github.com/ocolegro/HGCAL_LDMX`  <br />
     `git remote -v`  <br />
   (Note, you don't _have_ to name the remote repository "upstream", it's just a 
convention. You can give it whatever alias you want. However we'll always use "upstream" in this wiki.)
   * At any time, to checkout the "master" ("HEAD") branch of your fork, you can use:  <br />
     `git checkout origin/master`

5. Making and committing changes to the code
   * If you make any changes to files and want to commit them to your fork, you can 
first check the status of your local files using:  <br />
     `git status`
   * This will give you a list of modified files, which you can first "add" using:  <br />
     `git add <modified_file_name>`  <br />
     or, to add all modified tracked and untracked files:  <br />
     `git add -A`
   * Then commit the changes using:  <br />
     `git commit -m "some commit message" <modified_file_name>`  <br />
     or, to commit all changes:  <br />
     `git commit -m "some commit message"`
   * To check if you are in sync with the remote repository and get in sync if not: <br />
      * Long version: <br />
         * First "fetch" info from the remote repository:  <br />
	   `git fetch upstream`
         * If you want to see the available branches (both local and remote):  <br />
	   `git branch -a`
         * If you want to see the log of commits to say the "upstream/master" branch:  <br />
	   `git log upstream/master`
         * If you want to check the differences between "upstream/master" and your local version:  <br />
	   `git diff upstream/master`
         * Merge changes in the remote branch into your local version:  <br />
	   `git merge upstream/master`  <br />
      * If you want to skip the intermediate steps: <br />
         * For the master branch, you can do `git fetch upstream` and `git merge upstream/master` together using <br />
           `git pull upstream master`
         * For the 74X branch, do <br />
           `git fetch upstream` <br />
           followed by <br />
           `git merge upstream/74X`
      * Having merged changes in the central remote repository with your local 
repository, you can upload your local changes to your fork's master branch:  <br />
        `git push origin master`
6. Propagating your changes to the central repository
   * You can now generate a "pull" request to have your changes merged into the 
     central remote repository by going to the url of your fork, looking for the "Pull 
     Requests" button, and generating a "New Pull Request". Describe what you've 
     changed and add any comments you'd like.
2. In order to sync your fork with the remote repository, run:  <br />
   * For the master branch of the upstream repository: <br />
     `git pull upstream master`
   * Then, push any changes to your fork:  <br />
      * If you're working with your master branch: <br />
        `git push origin master`

#### Set up your release area:
* For the master branch : <br />
   `chmod 777 compile.sh`  <br />
   `./compile.sh`  <br />



## Running:
* You can find a 1-slide snapshot of our framework setup here: <br />
        [https://www.dropbox.com/s/fyyhoiaymsxh9se/framework_flow.pdf?dl=0](https://www.dropbox.com/s/fyyhoiaymsxh9se/framework_flow.pdf?dl=0) <br />
* The idea behind the framework is to first run on MiniAOD and produce fairly simple
~flat TTrees which store the relevant information about the event and physics
objects. To see how this works try out the "TestAnalyzer", an EDAnalyzer located
in the AnalysisBase/Analyzer package. To run it on a single ttbar MC file (in the 
MiniAOD data format):  <br />
	`cd AnalysisBase/Analyzer/test/` <br />
        `cmsRun runTestAnalyzer.py maxEvents=1000`
* This will produce a simple ROOT file with a flat TTree called "evttree_numEvent1000.root". The 
variables which are filled can be explored in the various "Filler" modules defined
in AnalysisBase/Analyzer. For more details on the configuration used to generate the
TTree, have a look at <br />
        `AnalysisBase/Analyzer/plugins/TestAnalyzer.cc`  <br />
	`AnalysisBase/Analyzer/src/PhysicsAnalyzer.cc`  <br />
        `AnalysisBase/Analyzer/python/analyzer_configuration_cfi.py`
* The next step is to run over the flat TTrees and run your desired physics analysis.
To help with this, there is a "TreeReader" framework setup in the
`AnalysisTools/TreeReader` and `AnalysisBase/TreeAnalyzer` sub-packages. To try a
simple demonstration of the functionality: <br />
	`cd AnalysisMethods/macros`  <br />
        `root -l -q -b readTreeDemo.C+` <br />
This doesn't do much, just prints out a bunch of information based on the input TTree.
For a more "physics" example of what can be done, look at the `processSingleLepton.C`
macro, which can also be run over the same input TTree:
        `root -l -q -b 1LepSearchRegions/processSingleLepton.C+` <br />
and will produce a root file with some histograms in a `run/plots` sub-directory. For
help with running over multiple TTrees corresponding to different samples, the `README`
file in the `AnalysisMethods/macros` directory provides instructions to run over
existing ntuples available on EOS at CERN or at FNAL and produce some plots.