## 1) Installing the requirements

Make sure your system fits with the [requirements](https://github.com/AzerothCore/azerothcore-wotlk/wiki/Requirements).

## 2) Getting the source files

`git clone git@github.com:AzerothCore/azerothcore-wotlk.git azerothcore`

## 3) Compiling

`cd azerothcore`

`mkdir build; cd build`

Before running the following command, replace `/home/youruser/azeroth-server/` with the path of the server installation (where you want to place the compiled binaries):

`cmake ../ -DCMAKE_INSTALL_PREFIX=/home/youruser/azeroth-server/ -DTOOLS=0 -DSCRIPTS=1`

Replace `4` with the number of threads that you want to execute:

`make -j 4`

`make install`

## 4) Setting the configuration files

TODO

## 5) Download the data files

TODO

## 6) Setting up the database

TODO

## 7) Starting the servers

TODO