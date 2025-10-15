### Machine setup
To work with on this project you will need next tools installed on your machine:
        
- [Git](https://git-scm.com/) is being used as source control system.
- Since project is written in Java you will need a java development kit v21.0+, that you can be installed with help of [sdkman](https://sdkman.io/).
- You need to [install maven](https://sdkman.io/sdks/maven/) as it is being used for managing dependencies.

---


### Cloning the repository

After setting up everything, you can clone the repository:

```
git clone https://github.com/maxmakovskiy/dai_practicalwork1_liao_makovskyi_wu.git
```

---


### Installing and building
To be compeleted ...


### Submitting a pull request
- Better choose an issue with `good first issue` label.

- Make sure that your `main` branch is up to date by running:
```
git pull origin main
```

- Create branch directly from the assigned to you issue

- After changes have been done, open pull request and assign someone from authors () as a reviewer

- Wait until you changes will be reviewed

- If your PR has been aproved, but a merge is not possible then you need to rebase your branch on main with:
```
git rebase -i main
```
And then force push your rebased branch with:
```
git push -f origin [name of your branch]
```