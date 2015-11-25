# Releasing Rx-OkHttp library

To release rx-okhttp library do the following:

```
$ gdw release
$ git checkout <release tag>
$ gdw clean build install
$ gdw uploadArchives
```