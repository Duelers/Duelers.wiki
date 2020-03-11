This is a short developer guide for how to go from working software to a release. 

## Build Artifacts

Build the JAR and EXE files using Maven (i.e. `mvn clean package`)

## Build Tools

In `./tools` you may find additional tools that need to be built.
Please follow any readme you find there.

## Update Build Number
In the Resources Directory there should be a “version.txt” file. Ensure that the number displayed in this file matches the number given in the patch notes.

Commit this change to Master.

## Update Documentation

* Check that all user guides are kept up-do-date.
* Check that all dev guides (including this document) are up-to-date.

## Create Release
1. Use the [release template](https://github.com/Duelers/Duelers/wiki/Release-Template) to create a **draft** [release](https://github.com/Duelers/Duelers/releases).
1. Make sure to create a new [tag](https://github.com/Duelers/Duelers/tags) in that release UI in the form of existing tags.
1. Attach the `Client/target/client-*-shaded.jar` and `Client/target/CardBoard.exe` files from your build to the release.
1. Save the draft and get someone else to sign off on the release in Discord.
1. Publish the release.

## Advertising

Notify all relevant persons about the release, and start the advertising process.

This may include reddit posts, discord announcements, etc.

## Backups

As a preventive measure against bad actors, backup the source code for the release. This can be as simple as forking the repo and making sure you `pull origin master && push fork master` each release, or as complex as downloading the `.zip` for the repository and throwing it up somewhere in the cloud or the forums. 
