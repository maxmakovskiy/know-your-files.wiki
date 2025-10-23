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

Installing dependencies could be done with:
```
mvn dependency:go-offline 
```

To package application:
```
mvn clean package
```

Although, repo includes config files for Intellij Idea that define running configuration.

### Recommended
Install git hook for [spotless (code formatter)](https://github.com/diffplug/spotless/tree/main/plugin-maven#java) with:
```
mvn spotless:install-git-pre-push-hook 
```
it will run `mvn spotless:check` + `mvn spotless:apply` (if issues are found) each time you push your branch.

### Submitting a pull request
- Make a fork

- Choose an issue with `good first issue` label

- Make sure that your `main` branch is sync and up to date

- Create branch

- After changes have been done, open pull request and assign someone from authors as a reviewer

- Wait until you changes will be reviewed