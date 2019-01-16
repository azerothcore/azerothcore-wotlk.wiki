TODO: THIS DOCUMENT IS JUST A DRAFT, WILL BE UPDATED SOON

- Put your data files into `docker/worldserver/data/`

```
cp docker/worldserver/etc/worldserver.conf.dockerdist docker/worldserver/etc/worldserver.conf
```

```
cp docker/authserver/etc/authserver.conf.dockerdist docker/authserver/etc/authserver.conf
```

```
bash bin/acore-docker-build
```

```
docker-compose up
```
