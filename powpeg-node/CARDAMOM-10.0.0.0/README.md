# powpeg-node CARDAMOM-10.0.0.0

* Source: https://github.com/rsksmart/powpeg-node
* Tag: `CARDAMOM-10.0.0.0`

## Build

```
$ docker build -t powpeg-node/cardamom-10.0.0.0 .
```

## Verify

The last step of the build prints the sha256sum of the files, if, for any reason there's a need to recheck the hash the following commands can be used to generate them.

```
$ docker run --rm powpeg-node/cardamom-10.0.0.0 bash -c 'sha256sum * | grep -v javadoc.jar'
a6665f3b8392eef6a857ba0c79ef7bd0a46521d11755ce0e3885cc72e0dd7806  federate-node-CARDAMOM-10.0.0.0-all.jar
bebfe0cd495e172f0c4a2a8d971eb302e726dc691a20348a3bb938d8e0f99c97  federate-node-CARDAMOM-10.0.0.0.jar
af65c6da705163e29101086e330587c45bef122b8daba6675e8b8294ced0fd10  federate-node-CARDAMOM-10.0.0.0-sources.jar
```

## (Optional) Extract JAR from image

```
$ cid=$(docker run -d powpeg-node/cardamom-10.0.0.0 /bin/true)
$ docker cp "$cid":/home/rsk/ ./libs/
$ docker rm "$cid"
```
