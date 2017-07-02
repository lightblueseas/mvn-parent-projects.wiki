We use the gitflow branch model for create release version. Use the eclipse-plugin for it.

When the develop branch is ready for a new release what are the steps to make a new release version?

Here is the description how to release a new stable version of the develop branch:

- Update all SNAPSHOT version in the pom with release versions.
- Update the mvn version in README.md file.
- In eclipse select project go to context menu and select Team -> Git Flow -> Start Release. A dialog pops up where you can enter the release number. Click OK. You can see now that you are on a new release branch.
