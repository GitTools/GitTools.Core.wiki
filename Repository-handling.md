This page describes the handling of repositories in all GitTools applications.

# Abstraction layer

TODO: write docs about the super cool abstraction layer

# Under the hood: repositories

GitTools.Core uses libgit2sharp to interact with Git repositories. In order to interact with a repository, it must have a local .git directory to work with. Some build servers support this on the build agents, but others don't. In order to support all build servers, GitTools.Core also supports dynamic repositories, a.k.a. JIT repositories.

## Local repositories

Local repositories are handled very easily. GitTools.Core creates a `GitContext` around the .git directory and can interact with the local repository.

## Dynamic repositories

Dynamic repositories will automatically clone and/or fetch the required branches. Once it is done, a dynamic repository can be treated as a local repository. Below is pseudo code of the workflow of dynamic repositories:

```
var isDynamicRepository = CheckForExistingDotGitDirectory();
if (!isDynamicRepository)
{
    return;
}

var existingDynamicRepository = CheckForExistingDynamicRepositoryInTempDirectory();
if (!existingDynamicRepository)
{
    BareCloneDynamicRepository();
}

SwitchToRightBranch();

FetchLatestChangesForBranch();

```