# OSSRH

```sh
$ mvn release:prepare
$ git push --tags
$ mvn release:perform
```

Note: This should also deploy the packages to Github.

# Github

```sh
$ mvn -P release,github clean deploy
```

Might need `-Dmaven.wagon.http.pool=false`