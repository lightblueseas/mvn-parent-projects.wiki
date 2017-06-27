If you change the version of the parent pom version and you have a multi-module project you can change the version of the child projects by changing the version in the parent project and execute the following command:

```shell
mvn -N versions:update-child-modules
```

This will change all versions of the child projects.

For a more detailed explanation you can follow [this](http://www.mojohaus.org/versions-maven-plugin/examples/update-child-modules.html) link.