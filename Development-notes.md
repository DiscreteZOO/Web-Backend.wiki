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