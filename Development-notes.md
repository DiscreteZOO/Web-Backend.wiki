# Theme development with `theme-kit`

In the folder `website/theme-kit` run
```shell
gulp watch
```

# Running the Scalatra application

In the folder `zooapp`:
```shell
$ sbt
> jetty:start
```
To automatically restart the application on code changes:
```shell
$ sbt
> ~;jetty:stop;jetty:start
```