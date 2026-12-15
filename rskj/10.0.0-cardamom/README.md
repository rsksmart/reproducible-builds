# rskj CARDAMOM-10.0.0

* Source: https://github.com/rsksmart/rskj
* Tag: `CARDAMOM-10.0.0`

## Build

```
$ docker build -t rskj/10.0.0-cardamom .
```

## Verify

Run the following command to verify the sha256sum of the built artifacts matches the expected values:

```
$ docker run --rm rskj/10.0.0-cardamom sh -c 'sha256sum * | grep -v javadoc.jar'
355aa02b8a617295eed8a60e3c8a497531e409e9890c74ed72041a48033af7ce  rskj-core-10.0.0-CARDAMOM-all.jar
7ef477c4fe0b98df006051a693a6c2e9dd064d7cd941a84f70b35a7a39b82355  rskj-core-10.0.0-CARDAMOM-sources.jar
4345d9ca107e1920a4ede44e2282432294446365ae2e87ab4b183c70d1047b81  rskj-core-10.0.0-CARDAMOM.jar
c64b315e7409e5c6dfeaebbcd5b7384b1e12fc75a8853459f9dcc2d0a1bb0f19  rskj-core-10.0.0-CARDAMOM.module
77d4c7f0c56c437b622358390a091ef3cf423c3f448759fab8440da080ab9534  rskj-core-10.0.0-CARDAMOM.pom
```

## (Optional) Run RSK Node
```
$ docker run -d rskj/10.0.0-cardamom
```

## (Optional) Extract JAR from image

```
$ cid=$(docker run -d rskj/10.0.0-cardamom /bin/true)
$ docker cp "$cid":/home/rsk/ ./libs/
$ docker rm "$cid"
```
