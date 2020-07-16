# ``pfioh`` command: ``pullPath`` (``zip``)

## Abstract

This page describes the ``pullPath`` command to ``pfioh``. It is used to ``pull`` a directory tree to a remote server. In this example, the tree is zipped up at the remote server, transferred locally, and then unzipped at the specified local destination.

## Preconditions

* A <tt>HOST_IP</tt> environment variable that denotes the IP of the host housing the service. In Linux, you can do:

```bash
export HOST_IP=$(ip route | grep -v docker | awk '{if(NF==11) print $9}')
```

* Make sure that ``pfioh`` has been started (see [here](https://github.com/FNNDSC/pfioh/wiki/pfioh-startup) for more info):

```bash
pfioh --forever --httpResponse --storeBase=/tmp --createDirsAsNeeded
```

## ``msg`` summary ##

The ``msg`` payload of the REST interaction with ``pfioh`` is:

```json
{  "action": "pullPath",
    "meta": {
        "remote": {
            "path":         "/tmp/small"
        },
        "local": {
            "path":         "/tmp/tempdir",
            "createDir":    true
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

## ``pullPath``


### ``pfurl`` calling syntax

Assuming satisfied preconditions, let's pull a directory tree from the remote machine/host to the remote local machine:

```bash
pfurl --verb POST --raw --httpResponseBodyParse \
      --http ${HOST_IP}:5055/api/v1/cmd \
      --msg \
'{  "action": "pullPath",
    "meta": {
        "remote": {
            "path":         "/tmp/small"
        },
        "local": {
            "path":         "/tmp/tempdir",
            "createDir":    true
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

## return payload

The above call returns the JSON string:

```json
"{\n    \"stdout\": {\n        \"compress\": {\n            \"localOp\": {\n                \"move\": {\n                    \"msg\": \"Multiple file move successful.\",\n                    \"status\": true\n                },\n                \"stream\": {\n                    \"fileWritten\": \"/tmp/unpack-bdf3eb79-0f7e-4942-8632-427b75e9daff/bdf3eb79-0f7e-4942-8632-427b75e9daff.zip\",\n                    \"filesize\": \"29,159\",\n                    \"msg\": \"Write successful.\",\n                    \"status\": true,\n                    \"timestamp\": \"2020-07-16 14:18:32.093841\"\n                },\n                \"unzip\": {\n                    \"fileProcessed\": \"/tmp/unpack-bdf3eb79-0f7e-4942-8632-427b75e9daff/bdf3eb79-0f7e-4942-8632-427b75e9daff.zip\",\n                    \"filesize\": \"29,159\",\n                    \"msg\": \"unzip operation successful\",\n                    \"path\": \"/tmp/unpack-bdf3eb79-0f7e-4942-8632-427b75e9daff\",\n                    \"status\": true,\n                    \"timestamp\": \"2020-07-16 14:18:32.096458\",\n                    \"zipmode\": \"r\"\n                }\n            },\n            \"msg\": \"Multiple file move successful.\",\n            \"remoteServer\": {\n                \"msg\": \"PULL successful\",\n                \"response\": \"<truncated>\",\n                \"size\": \"2\",\n                \"status\": true,\n                \"timestamp\": \"2020-07-16 14:18:32.092566\"\n            },\n            \"status\": true\n        },\n        \"localCheck\": {\n            \"check\": {\n                \"action\": \"pullPath\",\n                \"dir\": \"/tmp\",\n                \"isdir\": true,\n                \"isfile\": false,\n                \"msg\": \"Created new local path\",\n                \"status\": true\n            },\n            \"msg\": \"Check on local path successful.\",\n            \"status\": true,\n            \"timestamp\": \"2020-07-16 14:18:32.063835\"\n        },\n        \"msg\": \"Multiple file move successful.\",\n        \"remoteCheck\": {\n            \"msg\": \"Check on remote path successful.\",\n            \"response\": {\n                \"data\": {\n                    \"status\": true\n                },\n                \"status\": true\n            },\n            \"size\": \"2\",\n            \"status\": true,\n            \"timestamp\": \"2020-07-16 14:18:32.078797\"\n        },\n        \"status\": true\n    }\n}"
```

## `oneShot`

If `--oneShot` is passed to `purl`, then a server control message is transmitted after the file IO event that effectively shuts down the remote server:

```bash
pfurl --verb POST --http ${HOST_IP}:5055/api/v1/cmd/ --oneShot --msg \
```


--30--

