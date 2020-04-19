# Images API:

```java
final Docker docker = ...;
final Images images = docker.images();
```
* [Pull an Image](https://github.com/amihaiemil/docker-java-api/wiki/_new#pull-an-image)
* [Import an Image]()
* [Import Images from Tar File](https://github.com/amihaiemil/docker-java-api/wiki/_new#import-images-from-tar-file)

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