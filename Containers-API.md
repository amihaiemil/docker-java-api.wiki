# Containers API:

```java
final Docker docker = ...;
final Containers containers = docker.containers();
```
* [Iterate Running Containers](https://github.com/amihaiemil/docker-java-api/wiki/#iterate-running-containers)
* [Iterate All Containers]()

## Iterate Running Containers
You can iterate over all of the running containers like this:
```java
for(final Container running : containers) {
//...
}
```

## Iterate All Containers
You can iterate over all containers like this:
```java
for(final Container running : containers.all()) {
//...
}
```