# powpeg-node VETIVER-9.0.5.0

* Source: https://github.com/rsksmart/powpeg-node
* Tag: `VETIVER-9.0.5.0`

## Build

```
$ docker build -t powpeg-node/vetiver-9.0.5.0 .
```

## Verify

The last step of the build prints the sha256sum of the files, if, for any reason there's a need to recheck the hash the following commands can be used to generate them.

```
$ docker run --rm powpeg-node/vetiver-9.0.5.0 bash -c 'sha256sum * | grep -v javadoc.jar'
fa3dafb25c39e19eed298f99270f518dea62092b87921d66fd1d316d61e8cfa9  federate-node-VETIVER-9.0.5.0-all.jar
9243610e74cbb41fe0263c5d74417c703049aac4866ab5832042f66fbb6b42af  federate-node-VETIVER-9.0.5.0.jar
baea099981222e67c099bd13de7596e88abcf80d7bae9a5ff0ac9c16d5246e6c  federate-node-VETIVER-9.0.5.0-sources.jar
```

## (Optional) Extract JAR from image

```
$ cid=$(docker run -d powpeg-node/vetiver-9.0.5.0 /bin/true)
$ docker cp "$cid":/home/rsk/ ./libs/
$ docker rm "$cid"
```
