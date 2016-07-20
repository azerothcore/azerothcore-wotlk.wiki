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

Inside the directory where you installed the binaries (e.g. `/home/youruser/azeroth-server/`), open the `/etc` directory, then:

- copy the file `authserver.conf.dist` and rename it to `authserver.conf`
- copy the file `worldserver.conf.dist` and rename it to `worldserver.conf`

Open both `authserver.conf` and `worldserver.conf` files and go to the `MYSQL SETTINGS` section, then set the variables:

`LoginDatabaseInfo     = "127.0.0.1;3306;root;your_password;auth"`

`WorldDatabaseInfo     = "127.0.0.1;3306;root;your_password;world"`

`CharacterDatabaseInfo = "127.0.0.1;3306;root;your_password;characters"`

replacing `your_password` with the password of your MySQL server root user
(the `authserver.conf` has the `LoginDatabaseInfo` variable only).

In the worldserver.conf file, also set:

`DataDir = "/home/youruser/azeroth-server/data"`

replacing `/home/youruser/azeroth-server` with the path where you installed the binaries.

## 5) Download the data files

Go to the directory of your azeroth server (e.g. `/home/youruser/azeroth-server`) and create a new directory named `data`

Download [this archive](https://mega.nz/#F!FMYzASKA!M-RY7OgXUR0nhWpnPKwusg). It contains several archives, extract all of them placing the extracted `dbc`, `maps`, `mmaps`, `vmaps` directories inside the data directory.

## 6) Setting up the database

TODO

## 7) Starting the servers

TODO