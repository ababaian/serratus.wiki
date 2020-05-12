# Serratus Gitflow
See also: [Repository organization](repo.md)

Serratus requires [`git`](https://guides.github.com/introduction/git-handbook/) for version control and to manage contributions from many authors.

To download or clone the `serratus` repository locally use:
```
git clone https://github.com/ababaian/serratus.git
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
In `git` there are independent working copies of the code-base called `branches`. Each contributor works on his/her own branch, and this does not interact with other branches.

```
# Create a development branch called `suzy` to run an experiment
git branch sally
# Move to your branch
git checkout sally
```

### <Name> Branch
For [Running an Experiment]() you should work on your own branch named with your initials/id.

### <feature>-dev Branch
If you're developing a feature for integration into the `Serratus` codebase, you should name your branch `<feature_your_developing>-dev` or `<name>-dev` if it's multiple things.


Now you can modify any of the files in your local `~/serratus/`, when you're ready to save your work (say I modified `serratus/docker/Dockerfile`)

```
# Stage your changes
git add docker/Dockerfile

# Check the status of what changes are staged and what is not staged
git status

# Commit your changes to version control
git commit -m "Short description of what these changes accomplished"

# End of the work-day, back-up your changes to the online github repository
git pull # download others changes from the online repo
git push # upload your changes to the online repo 
```

## Pull Request to Merge Work
When you've finished a larger unit of work, like completing a feature. Your `branch` changes can be combined with the `master` branch and into production code. This is called issuing a "Pull Request".