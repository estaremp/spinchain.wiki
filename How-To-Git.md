**NOTE:** this is by no means intended to be a complete guide on _git_, just a bunch of very basic lines put together in order to facilitate the use of this code. There are many other options and functionalities. For a comprehensive guide see: https://www.tutorialspoint.com/git/index.htm

# GENERAL USAGE

##  Download the repository
In order to download a clean last version from the repository you have two options:
1. Open your terminal and type 
> git clone https://github.com/estaremp/spinchain.git
2. Go to https://github.com/estaremp/spinchain and download it as a [ZIP file](https://github.com/estaremp/spinchain/archive/master.zip).

Once it is in your local computer you can already set the desired parameters (in PARAMETERS.f90) and start running your calculations. See next page for details on installation requirements and how to run it. 

##  Update by overwriting
**NOTE:** this is dangerous as it will delete all the modifications you have done on your local version of the code and overwrite them with the version on the repository. 

If you want to update your local repository with the clean latest version on remote type:
> git reset --hard HEAD

> git pull

# FOR CONTRIBUTORS: 
**NOTE:** In order to contribute you have to do a pull request (see https://www.digitalocean.com/community/tutorials/how-to-create-a-pull-request-on-github#create-pull-request).

## Fork
You will first need to fork the project.

<img src="http://assets.digitalocean.com/articles/eng_python/PullRequest/GitHubRepo.gif" width="400" height="300">

This will create a copy in your account. You will then need to clone the copy from your repository to your local computer.

## Start a new development line
If you wish to modify the code or add a functionality to the project, you can create a branch. This is very useful when multiple contributors work on the same project. Branches allow us to separate the project development into different and independent processes, away from the main development line called _master_. This way, you can be modifying and testing some new functionality in an isolated manner, such that you cannot break the main core of the project or interfere with anyone working from some other branch. 

To create a branch:

> git branch _name_of_your_branch_

To see a list with all the branches (the one marked with a * indicates the branch where you currently are):

> git branch

To move from one branch to another:

> git checkout _name_of_target_branch_

You can now work from that branch and start coding your new functionality either by generating new files of code or modifying the existent ones. Also, you can keep control of the versions by pulling your new content into the repository (also there isolated as a branch). 

In order to do this you first need to add the modifications into a _stagging area_:

> git add .

Then once we are sure we want to accept the changes we can commit them:

> git commit -m '_write_some_descriptive_message_of_what_is_done'

No you are ready to push your branch to the repository. 

> git push origin _name_of_your_branch_

You now have it saved both in your local directory and the remote repository. You can retrieve the version from your branch by doing a pull request:

> git pull _name_of_your_branch_

And similarly keep adding updates to the remote repository by following the previous process (ADD - COMMIT - PUSH). 

If you want to delete a branch:

> git checkout master

> git branch -D _name_of_your_branch_

## Move changes to the main development line

Once you are very happy with your new functionality and think that it might indeed benefit the structure of the project, you can merge your branch with the main line of the code. 

**NOTE:** this will not be automatically updated to the main repository _master_ unless the original author (here _estaremp_) accepts the changes. For that you first need to create a pull request to discuss the merge. So please, make sure your modifications are well tested and documented. 

