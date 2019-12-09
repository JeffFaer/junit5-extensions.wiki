# OSSRH

```sh
$ mvn release:prepare
$ git push --follow-tags
$ mvn release:perform
```

Note: This doesn't seem to deploy the package to Github.

# Github

```sh
$ git checkout junit5-extensions-${VERSION:?}
$ mvn -P release,github -Dmaven.wagon.http.pool=false clean deploy
```