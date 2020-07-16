# ``pfioh`` command: ``pushPath`` (absolute) (``zip``)

## Abstract

This page describes the ``pushPath`` command to ``pfioh``. It is used to ``push`` a directory tree to a remote server. In this example, the tree is zipped up at the source, and then unzipped to a specific location on the remote server. For an example of using the `keystore` mechanism, see [here](https://github.com/FNNDSC/pfioh/wiki/pfioh-command:-pushPath-(keystore)-using-zip)

## Preconditions

* This page assumes that ``pfioh`` is listening on: ``${HOST_IP}:5055``.

```
export HOST_IP=$(ip route |\
                 grep -v docker |\
                 awk '{if(NF==11) print $9}')
```


* Make sure that ``pfioh`` has been started (see [here](https://github.com/FNNDSC/pfioh/wiki/pfioh-startup) for more info):

```bash
pfioh --forever --httpResponse --storeBase /tmp
```

## ``msg`` summary ##

The ``msg`` payload of the REST interaction with ``pfioh`` is:

```json
{  "action": "pushPath",
    "meta": {
        "remote": {
            "path":         "/tmp/sbin"
        },
        "local": {
            "path":         "/usr/sbin"
        },
        "transport": {
            "mechanism":    "compress",
            "compress": {
                "archive":  "zip",
                "unpack":   true,
                "cleanup":  true
            }
        }
    }
}
```

## ``pushPath``

### ``pfurl`` calling syntax

Assuming satisfied preconditions, let's push a directory tree from the machine/host running ``purl`` to the remote machine:

```bash
pfurl --verb POST --httpResponseBodyParse \
      --raw --http ${HOST_IP}:5055/api/v1/cmd \
      --msg \
'{  "action": "pushPath",
    "meta": {
        "remote": {
            "path":         "/tmp/tempdir"
        },
        "local": {
            "path":         "/tmp/small"
        },
        "transport": {
            "mechanism":    "compress",
            "compress": {
                "archive":  "zip",
                "unpack":   true,
                "cleanup":  true
            }
        }
    }
}' --quiet --jsonpprintindent 4  
```

#### Using the dockerized version of `pfurl`

To use the dockerized version of `pfurl`, and assuming a `pfioh` on the given IP:

##### Calling `docker` directly

The helper script just creates a ``docker run`` command line string. You can run this string directly without using the helper script and directly calling the ``docker`` app:

```bash
docker run --name pfurl -v /home:/Users \
           --rm -ti fnndsc/pfurl --verb POST \
           --httpResponseBodyParse --raw \
           --http ${HOST_IP}:5055/api/v1/cmd \
           --msg \
'{  "action": "pushPath",
    "meta": {
        "remote": {
            "path":         "/tmp/tempdir"
        },
        "local": {
            "path":         "/tmp/small"
        },
        "transport": {
            "mechanism":    "compress",
            "compress": {
                "archive":  "zip",
                "unpack":   true,
                "cleanup":  true
            }
        }
    }
}' --quiet --jsonpprintindent 4  
```

This will push the local ``/usr/sbin`` directory out to the remote machine and unpack to the remote machine's ``/tmp`` directory. Note that the ``zip`` compression will not preserve file mode bits (executable files need to have their execute bit explicitly set again).

## return payload

The above call returns the JSON string:

```json
{\n    \"stdout\": {\n        \"compress\": {\n            \"local\": {\n                \"zip\": {\n                    \"fileProcessed\": \"a5f26f80-bb7d-4c0c-a3da-7c0ceeeb29fc.zip\",\n                    \"filesize\": \"29,159\",\n                    \"msg\": \"zip operation successful\",\n                    \"path\": \"/tmp/small\",\n                    \"status\": true,\n                    \"timestamp\": \"2020-07-16 14:23:39.319497\",\n                    \"zipmode\": \"w\"\n                }\n            },\n            \"msg\": \"File written successfully!\",\n            \"remoteServer\": {\n                \"User-agent\": \"PycURL/7.43.0.5 libcurl/7.69.1 OpenSSL/1.1.1g-fips zlib/1.2.11 brotli/1.0.7 libidn2/2.3.0 libpsl/0.21.0 (+libidn2/2.3.0) libssh/0.9.4/openssl/zlib nghttp2/1.41.0\",\n                \"msg\": \"File written successfully!\",\n                \"postop\": {\n                    \"status\": false,\n                    \"timestamp\": \"2020-07-16 14:23:39.343111\"\n                },\n                \"status\": true,\n                \"write\": {\n                    \"file\": \"/tmp/tempdir\",\n                    \"msg\": \"File written successfully!\",\n                    \"status\": true,\n                    \"timestamp\": \"2020-07-16 14:23:39.343098\"\n                }\n            },\n            \"status\": true\n        },\n        \"localCheck\": {\n            \"check\": {\n                \"action\": \"pushPath\",\n                \"dir\": \"/tmp/small\",\n                \"isdir\": true,\n                \"isfile\": false,\n                \"msg\": \"\",\n                \"status\": true\n            },\n            \"msg\": \"Check on local path successful.\",\n            \"status\": true,\n            \"timestamp\": \"2020-07-16 14:23:39.301200\"\n        },\n        \"msg\": \"File written successfully!\",\n        \"remoteCheck\": {\n            \"msg\": \"Check on remote path successful.\",\n            \"response\": {\n                \"data\": {\n                    \"status\": true\n                },\n                \"status\": true\n            },\n            \"size\": \"2\",\n            \"status\": true,\n            \"timestamp\": \"2020-07-16 14:23:39.314961\"\n        },\n        \"status\": true\n    }\n}

```

## `oneShot`

If `--oneShot` is passed to `pfurl`, then a server control message is transmitted after the file IO event that effectively shuts down the remote server after processing the JSON directive:

```bash
pfurl --verb POST --http ${HOST_IP}:5055/api/v1/cmd/ --oneShot --msg \
```


--30--

