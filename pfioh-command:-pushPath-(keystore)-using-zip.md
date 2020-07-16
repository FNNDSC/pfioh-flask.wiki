# ``pfioh`` command: ``pushPath`` (keystore) (``zip``)

## Abstract

This page describes the ``pushPath`` command to ``pfioh``. It is used to ``push`` a directory tree to a remote server. In this example, the tree is zipped up at the source, and then unzipped to a location on the remote server handled internally by `pfioh` and tagged to a `keystore` mechanism. For an example of using absolute addressing, see [here](https://github.com/FNNDSC/pfioh/wiki/pfioh-command:-pushPath-(absolute)-using-zip).

Using a `keystore` mechanism means that the client does not need any specific knowledge about the filespace topology in the remote location. Essentially, the client sends a key (just a string of text) that `pfioh` associates with some location in its filespace. Subsequently, the client then refers to the remote storage location using this key.

## Preconditions

* This page assumes that ``pfioh`` is listening on: ``172.17.0.2:5055``.
* Make sure that ``pfioh`` has been started (see [here](https://github.com/FNNDSC/pfioh/wiki/pfioh-startup) for more info):

```bash
pfioh --forever --httpResponse --storeBase /tmp
```

## ``msg`` summary ##

First, the client needs to send a string of text that the service will associate with an internal storage location of its own choosing:

```json
{
    "action":   "internalctl",
    "meta": {
           "var":          "key2address",
           "compute":      "jid-1234"
       }
}
```
Here, the string `jid-1234` is the key text.

Once set, the client uses `{"key": "jid-1234"}` to refer to this location in the remote filesystem space:

```json
{  "action": "pushPath",
    "meta": {
        "remote": {
            "key":         "jid-1234"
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
}
```

## ``pushPath``

### ``pfurl`` calling syntax

Assuming satisfied preconditions, let's push a directory tree from the machine/host running ``purl`` to the remote machine:

```bash
pfurl --verb POST --raw --http ${HOST_IP}:5055/api/v1/cmd --msg \
'{  "action": "pushPath",
    "meta": {
        "remote": {
            "key":         "jid-1234"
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

##### Using the source repo 

If you have [cloned](https://github.com/FNNDSC/pfioh/wiki/clone) the source repo, you can ``cd`` to the root directory and execute the docker helper scripts in the ``docker-bin`` directory.

```bash
docker-bin/pfurl --verb POST --raw --http 172.17.0.2:5055/api/v1/cmd --msg \
'{  "action": "pushPath",
    "meta": {
        "remote": {
            "key":         "jid-1234"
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

##### Calling `docker` directly

The helper script just creates a ``docker run`` command line string. You can run this string directly without using the helper script and directly calling the ``docker`` app:

```bash
docker run --name pfurl -v /home:/Users --rm -ti fnndsc/pfurl --verb POST --raw --http 172.17.0.2:5055/api/v1/cmd --msg \
'{  "action": "pushPath",
    "meta": {
        "remote": {
            "key":         "jid-1234"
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
"{\n    \"stdout\": {\n        \"compress\": {\n            \"local\": {\n                \"zip\": {\n                    \"fileProcessed\": \"5dbbebb5-5ce8-4707-b2c7-99ccd3b1fe21.zip\",\n                    \"filesize\": \"29,159\",\n                    \"msg\": \"zip operation successful\",\n                    \"path\": \"/tmp/small\",\n                    \"status\": true,\n                    \"timestamp\": \"2020-07-16 14:27:05.943562\",\n                    \"zipmode\": \"w\"\n                }\n            },\n            \"msg\": \"File written successfully!\",\n            \"remoteServer\": {\n                \"User-agent\": \"PycURL/7.43.0.5 libcurl/7.69.1 OpenSSL/1.1.1g-fips zlib/1.2.11 brotli/1.0.7 libidn2/2.3.0 libpsl/0.21.0 (+libidn2/2.3.0) libssh/0.9.4/openssl/zlib nghttp2/1.41.0\",\n                \"msg\": \"File written successfully!\",\n                \"postop\": {\n                    \"status\": false,\n                    \"timestamp\": \"2020-07-16 14:27:05.969250\"\n                },\n                \"status\": true,\n                \"write\": {\n                    \"file\": \"/tmp/key-jid-1234/\",\n                    \"msg\": \"File written successfully!\",\n                    \"status\": true,\n                    \"timestamp\": \"2020-07-16 14:27:05.969229\"\n                }\n            },\n            \"status\": true\n        },\n        \"localCheck\": {\n            \"check\": {\n                \"action\": \"pushPath\",\n                \"dir\": \"/tmp/small\",\n                \"isdir\": true,\n                \"isfile\": false,\n                \"msg\": \"\",\n                \"status\": true\n            },\n            \"msg\": \"Check on local path successful.\",\n            \"status\": true,\n            \"timestamp\": \"2020-07-16 14:27:05.925175\"\n        },\n        \"msg\": \"File written successfully!\",\n        \"remoteCheck\": {\n            \"msg\": \"Check on remote path successful.\",\n            \"response\": {\n                \"data\": {\n                    \"status\": true\n                },\n                \"status\": true\n            },\n            \"size\": \"2\",\n            \"status\": true,\n            \"timestamp\": \"2020-07-16 14:27:05.938235\"\n        },\n        \"status\": true\n    }\n}"

    

```

## `oneShot`

If `--oneShot` is passed to `pfurl`, then a server control message is transmitted after the file IO event that effectively shuts down the remote server:

```bash
pfurl --verb POST --http 172.17.0.2:5055/api/v1/cmd/ --oneShot --msg \
```



--30--

