## Table of Contents
* [Recommended Setup](https://github.com/Duelers/Duelers/wiki/Setting-up-your-Development-Environment#recommended-setup)
* [Get Access](https://github.com/Duelers/Duelers/wiki/Setting-up-your-Development-Environment#get-access)
* [Installation](https://github.com/Duelers/Duelers/wiki/Setting-up-your-Development-Environment#installation)
* [Your First Commit](https://github.com/Duelers/Duelers/wiki/Setting-up-your-Development-Environment#your-first-commit)
* [Agile Development](https://github.com/Duelers/Duelers/wiki/Setting-up-your-Development-Environment#agile-development)

## Recommended Setup
Here are some recommendations for setting up your developer environment. 
While some things are essential (e.g Java, Git) other technologies (e.g code editors) are optional.

If you do not have a strong preference I would suggest that you use the recommended software. By using the same tools as other developers it will be easier to share useful tips and get help when stuck.

### Core Software
This is a list of all the things you simply MUST HAVE in order to do any meaningful development work.

* [Github](https://github.com/join)/[Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [Java 11 JDK](https://adoptopenjdk.net/?variant=openjdk11&jvmVariant=hotspot)
* [Maven](https://maven.apache.org/download.cgi). This may be available as a plugin for your code editor instead.

### Secondary Software
This is a list of software that you'll need in order to work on _certain areas_ of the code.

* [Python3.5+](https://www.python.org/downloads/) (for running utility scripts)

### Recommended Software
* Github Desktop (GUI for git, Windows)
* IntelliJ (decent code editor for JVM languages)
* Notepad++ (with Json parsing plugins, i.e 'JSTOOL')
* 7Zip (for creating/unpacking Cardboard releases)

## Get Access
As a developer you will need access to the github repository, the discord server and trello.
Trello
Trello is used for managing bug reports and ‘user stories’. Please ask for an invite.

Tickets and Bugs: https://trello.com/b/R65PoRQe/2duelyst-its-a-pun-to-do-list  
Project Roadmap & meeting minutes: https://trello.com/b/ZtTtOP17/duelyst-2-project-plan

### GitHub

The project's source code can be found here: https://github.com/Duelers

Please ask for an invite to join the organisation.

Tickets and bugs: https://github.com/Duelers/Duelers/issues
Project roadmap: https://github.com/Duelers/Duelers/projects

## Installation

### Tips and Tricks for Installing Java
ToDo

## Downloading and Running Source code

### GitHub
To download the source code and all assets, simply go to: https://github.com/Duelers/Duelers and download/fork the project.

### Maven
Maven is our current tool for build automation. Maven will download and install dependencies for you and is able to build the ‘jar’ file. 

The most common command you will want to use is `mvn clean package`.
This command will first remove previously built software, and then build and test the current source code.

Once you have built the software, try running the `*-shaded.jar` file found inside `./Client/target` directory.

## Your First Commit
### Process
Once you have access to the repository on github (or have a fork) you can start submitting changes. In general, the process should look a little like this:

1. Find/create an issue for the problem you wish to address. Assign yourself to it and move it to "In Progress" in the Project.
1. Create a branch (with a descriptive name)
1. Make changes to your local branch.
1. Commit your changes to the branch
1. Publish your branch (publishing allows other devs to help and/or know what you are working on)
1. Create a pull request (be sure to review your own changes, test that they work and write automated tests)
1. Code Review + Automated Tests (via Maven)
1. If the change passed step (7) the change is merged to master. Otherwise go back to step (3).

### Tips and Best Practices
To ensure that your change is accepted please consider the following:

1. Ensure that the change is desirable. 
1. Make the commit as small and as simple as possible. 
1. Follow all style or best practice guidelines you find. 

Regarding (1): This can be best done by monitoring Issues and/or talking to other developers on discord.

Regarding (2): Commits that tackle multiple issues at once are harder to code review, leading to delays. Moreover, if you change six things, five of which are good but one is bad then we can’t merge the good stuff until the bad is sorted. A much better approach (wherever possible) is to create separate branches for each individual issue. This approach will greatly improve team velocity.

Regarding (3): As of typing there are no official style guidelines for this project. Therefore you should default to using the best practices for the language in question and match whatever the style is of the file you're editing.

## Agile Development
This project is managed using agile methodologies with a flat hierarchy. 

### Manifesto for Agile Software Development

> We are uncovering better ways of developing
> software by doing it and helping others do it.
> Through this work we have come to value:

> Individuals and interactions over processes and tools
> Working software over comprehensive documentation
> Customer collaboration over contract negotiation
> Responding to change over following a plan

> That is, while there is value in the items on
> the right, we value the items on the left more.

### Philosophy
> “It is easier to ask for forgiveness than it is to ask for permission” - Grace Hopper.

For this project, we're keen to encourage a “Git shit done” mentality whereby everyone has a bias towards action. While discussions are useful, we’d much rather see working software. 

As part of agile, we should aim to move quickly, with fast and meaningful updates and releases (continuous integration/deployment). To achieve this, we should invest time in our tooling, infrastructure and code quality. We should also revise procedures frequently, aim to eliminate bottlenecks, and focus on improving robustness (i.e. ensure that the project can survive even if key people leave). 
