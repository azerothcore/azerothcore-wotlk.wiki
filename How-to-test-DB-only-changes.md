## Introduction

The main guide about [How to test a PR](https://github.com/azerothcore/azerothcore-wotlk/wiki/How-to-test-a-PR) will work for all kind of PRs. The complete list of PRs that need to be tested is available [here](https://github.com/azerothcore/azerothcore-wotlk/pulls?q=is%3Apr+is%3Aopen+label%3A%22Waiting+to+be+tested%22).

However it is common to have PRs that only make changes to the database (typically the `world` database).

For those PRs there is a simpler way to test them, which will be explained in this page.

## Requirements

This tutorial assumes that you:

- have a **recent** version of AzerothCore installed in your system (either using the [traditional setup](https://github.com/AzerothCore/azerothcore-wotlk/wiki/Installation) or the [Docker setup](https://github.com/azerothcore/azerothcore-wotlk/wiki/Install-with-Docker)).
- have a GitHub account, you can [register one here](https://github.com/join) for free.
- have a database client such as [HeidiSQL](https://www.heidisql.com/), Navicat or similar.


TODO