# Images API:

```java
final Docker docker = ...;
final Images images = docker.images();
```
* [Pull an Image](https://github.com/amihaiemil/docker-java-api/wiki/Images-API#pull-an-image)
* [Import an Image](https://github.com/amihaiemil/docker-java-api/wiki/Images-API#import-an-image)
* [Import Images from Tar File](https://github.com/amihaiemil/docker-java-api/wiki/Images-API#import-images-from-tar-file)
* [Delete (prune) Unused Images](https://github.com/amihaiemil/docker-java-api/wiki/Images-API#delete-prune-unused-images)
* [Filter Images](https://github.com/amihaiemil/docker-java-api/wiki/Images-API#filter-images)
* [Get Parent Docker](https://github.com/amihaiemil/docker-java-api/wiki/Images-API#get-parent-docker)

## Pull an Image
This will pull an image, from the Registry, to the Docker Engine.
```java
final Image helloWorld = images.pull("hello-world", "latest");
```

## Import an Image
This will import an Image, from the given URL and Repo, to the Docker Engine
```java
final Image imported = images.import(
    new URL("http://example.com/exampleimage.tgz"),
    "hello-world"
);
```

## Import Images from Tar File
This call will upload the read images to the Docker engine and return all of them (pre-existing and imported) back.
```java
final Images fromTar = images.importFromTar("/path/images.tar");
```

## Delete (prune) Unused Images
This call will delete all the unused images from the Docker Engine.
```java
images.prune();
```

## Filter Images
You can filter them by providing a ``Map`` of filters as explained in the [API Guide](https://docs.docker.com/engine/api/v1.40/#tag/Image):
```java
final Images filtered = images.filter(...);
```

## Get Parent Docker
Get the ``Docker`` instance to which the ``Images`` belong:
```java
final Docker parent = images.docker();
```