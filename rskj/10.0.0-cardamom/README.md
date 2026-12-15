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
6198c19e5dccac3d459f722fc4af73b730a58d8f99d42d2501c8767d098e51ea  rskj-core-10.0.0-CARDAMOM-all.jar
7ef477c4fe0b98df006051a693a6c2e9dd064d7cd941a84f70b35a7a39b82355  rskj-core-10.0.0-CARDAMOM-sources.jar
d40f3c9d3ddc342a0c5bec03d6a20b109a3ac373d7db6bf82a84f8959f97fce1  rskj-core-10.0.0-CARDAMOM.jar
fe945097c824dff2ba01ffe94350e74ca63f1785530cde5671a74b7b2f253cfe  rskj-core-10.0.0-CARDAMOM.module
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
