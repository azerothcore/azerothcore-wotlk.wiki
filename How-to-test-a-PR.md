## Introduction

At AzerothCore we care about game quality and stability. Because of this, **we do not push changes directly to the master branch**. Instead, whenever introducing a new change, we create a new [Pull Request](https://help.github.com/articles/about-pull-requests/) (often shortened in PR).

This allow us to properly **review and test** any change before it gets into production environments. Everyone who is able to install AzerothCore is also able to contribute by testing PRs. This guide will explain how to do it.

The more users help us with testing the PRs, the bigger will be our development activity in terms of speed and quality.

## What PRs need to be tested?

We label as [**Waiting to be tested**](https://github.com/azerothcore/azerothcore-wotlk/pulls?q=is%3Apr+is%3Aopen+label%3A%22Waiting+to+be+tested%22) all PRs that have already been completed by the author and had their code reviewed.

Clicking on the label above will show you the list of all PRs that need to be tested in order to get to the `master` branch.

## What do I need before testing a PR?

You need to:

- have AzerothCore installed in your system (either using the [traditional setup](https://github.com/AzerothCore/azerothcore-wotlk/wiki/Installation) or the [Docker setup](https://github.com/azerothcore/azerothcore-wotlk/wiki/Install-with-Docker)).
- have a GitHub account, you can [register one here](https://github.com/join) for free.

### Notes who cloned a fork of AzerothCore instead of the main repo:

It is typical to create and clone your own fork of AzerothCore if you are also a developer.
If that is your case, then you have to 

- add the main AzerothCore remote using:
```
git remote add upstream https://github.com/azerothcore/azerothcore-wotlk.git
```
- replace `origin` with `upstream` in all commands listed below

## Get the PR code to be tested

- Open a terminal and move to the directory of your AzerothCore sources, for example using `cd azerothcore-wotlk`.

![image](https://user-images.githubusercontent.com/75517/52176403-b6708480-27b2-11e9-93b0-9f3d3232e817.png)


- Check the ID of the PR that you want to test, it will appear in the URL and title of the PR. For example the ID of this PR is **1383**:  [https://github.com/azerothcore/azerothcore-wotlk/pull/1383](https://github.com/azerothcore/azerothcore-wotlk/pull/1383)

![image](https://user-images.githubusercontent.com/75517/52176395-9ccf3d00-27b2-11e9-9600-64206e7b33bc.png)

- Now you need to run the following commands by replacing "XXXX" with the ID of the PR that you want to test:

```git checkout -b pr-XXXX```

```git pull origin pull/XXXX/head```

The commands above will create a new local branch called `pr-XXXX` which will contain all the changes that need to be tested.

## Update your local server to apply the changes

Now you simply need to update your local server with the new changes. The procedure is analogue to a normal server update.

Basically you need to **recompile your sources** and **update the DB**.

### Using traditional setup

If you are using the traditional setup, you have to recompile following the steps of the [3) Compiling](https://github.com/azerothcore/azerothcore-wotlk/wiki/Installation#3-compiling) from the main setup guide.

You also need to update your DB. You can use the DB assembler to do that, but usually it's quicker to just manually importing the pending sql file(s) that the PR includes. Such file(s) are located under `data/sql/updates/pending_db_*`.

**Tip**: typically a PR consists of one new world update file located under `data/sql/updates/pending_db_world`. You can check which files have been added to spot any added sql files going to the "Files changed" tab of the PR page:

![image](https://user-images.githubusercontent.com/75517/52176720-ea4da900-27b6-11e9-8459-d58adf7fd50c.png)

Then start the server just the way you always do.

### Using Docker setup

If you are using the Docker setup, you can simply trigger the recompilation by running:

```./bin/acore-docker-build```

then to launch the server you have to destroy and recreate the containers using `docker-compose down` and `docker-compose up`.

**Note**: this will also automatically update your DB.

-----

To make sure you are correctly running your server with the PR, check the date and branch name in the output of the `server info` command. They should match with the PR.
