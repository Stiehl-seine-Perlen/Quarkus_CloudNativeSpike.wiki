# Initial Project Setup

https://quarkus.io/get-started/

## In a nutstell

In order to setup the project on a bash/zsh systems (Linux & MacOS) run
```bash
mvn io.quarkus.platform:quarkus-maven-plugin:2.16.5.Final:create \
    -DprojectGroupId=org.acme \
    -DprojectArtifactId=my-quarkus-project\ # replace my-quarkus-project name
    -Dextensions='resteasy-reactive'
```

For more primitive shells (like Windows using CMD) we need to change this command a bit
```cmd
mvn io.quarkus.platform:quarkus-maven-plugin:2.16.5.Final:create "-DprojectGroupId=org.acme" "-DprojectArtifactId=my-quarkus-project" "-Dextensions='resteasy-reactive'"
```

