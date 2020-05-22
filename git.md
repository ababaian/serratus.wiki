Serratus requires [`git`](https://guides.github.com/introduction/git-handbook/) for version control and to manage contributions from many authors.

To download or clone the `serratus` repository locally, run:
```
git clone https://github.com/ababaian/serratus.git
```


# Repository organization

```
serratus/
├── bin                     # Binaries and executable tools/modules         
├── containers              # Container make files and scripts for production
├── data                    # For _local_ storage of data (.gitignore)
├── doc                     # Documentation files
├── img                     # Visual assets and workflow diagrams
├── local                   # For _local_ storage of files (.gitignore)
├── notebook                # Shared electronic lab-notebook and associated data files.
├── packer                  # Creating standardized node images (AMI)
├── src                     # Source code for modules/tools used in Serratus
├── terraform               # Cloud resource definitions for cluster
├── CONTRIBUTING.md         
├── LICENSE
└── README.md
```

# Gitflow 

This project is managed by the [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/) pattern of git-branching. The only difference is that `master/origin` is for development and there is a seperate `production` branch for tagged versions being deployed until version 1.0.

The main or `master` branch is the development backbone. This is the operational code with completed experiments. You should not "push" directly to `master` but instead issue a "pull request" to merge your work

```
  ┌─● 0.1.4          ┌─● 0.1.5     # Tagged release used in production
master/origin───●────●───●──●──..  # master/origin : Production Ready Serratus    
 ├─● suzy───────┘    │   │  │      # Suzy's experimental working branch
 └──●───gui-dev─●─●──┘   │  │      # Frank is working on the GUI feature
                   hotfix└─●┘      # Suzy issues a tested hotfix to production            
```
## Experiments and Development are on Branches
In `git` there are independent working copies of the code-base called **branches**. Each contributor works on his/her own branch, and this does not interact with other branches.

```
# Create a development branch called `suzy` to run an experiment
git branch sally
# Move to your branch
git checkout sally
```

### _Name_ Branch
For [[Running an Experiment | exp]] you should work on your own branch named with your initials/id.

### _feature_-dev Branch
If you're developing a feature for integration into the `Serratus` codebase, you should name your branch `<feature_your_developing>-dev` or `<name>-dev` if it's multiple things.


Now you can modify any of the files in your local `serratus/`, when you're ready to save your work (say I modified `serratus/docker/Dockerfile`)


Stage your changes:
```
git add docker/Dockerfile
```
Check the status of what changes are staged and what is not staged:
```
git status
```
Commit your changes to version control:
```
git commit -m "Short description of what these changes accomplished"
```
End of the work-day, back-up your changes to the online GitHub repository:
```
git pull # download others changes from the online repo
git push # upload your changes to the online repo 
```

## Creating Pull Requests

[Create a Pull Request](https://github.com/ababaian/serratus/compare) when you've finished a larger unit of work, like completing a feature. Your branch changes can be combined with the `master` branch and into production code.