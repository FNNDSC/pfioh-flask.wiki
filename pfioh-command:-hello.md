# `pfioh` command: ``hello``

## Abstract

This page describes the ``hello`` command to ``pfioh``. It is used to simply test if a ``pfioh`` service is running and responding to requests.

## Preconditions

* This page assumes that ``pfioh`` is listening on: ``${HOST_IP}:5055`` where

```
export HOST_IP=$(ip route |\
                 grep -v docker |\
                 awk '{if(NF==11) print $9}') | awk '{print $1}'
```

* Make sure that ``pfioh`` has been started (see [here](https://github.com/FNNDSC/pfioh/wiki/pfioh-startup) for more info):

```bash
pfioh --forever --httpResponse --storeBase=/tmp --createDirsAsNeeded
```

## ``msg`` summary

The ``msg`` payload of the REST interaction with ``pman`` is:

```json
 {  "action": "hello",
         "meta": {
                 "askAbout":     "sysinfo",
                 "echoBack":     "Hi there!"
         }
 } 
```

## ``hello``

### ``pfurl`` calling syntax

Assuming satisfied preconditions, let's say ``hello`` to ``pfioh``. It will echo back some facts about the machine on which is it running.

```bash
pfurl --verb POST --raw --http ${HOST_IP}:5055/api/v1/cmd \
      --httpResponseBodyParse --jsonwrapper 'payload' \
      --msg \
 '{  "action": "hello",
         "meta": {
                 "askAbout":     "sysinfo",
                 "echoBack":     "Hi there!"
         }
 }' --quiet --jsonpprintindent 4 
```

# return payload

The returned JSON string from the call:

```json
{
    {
    "stdout": {
        "d_ret": {
            "name": "pfioh",
            "version": "2.2.0.6",
            "sysinfo": {
                "system": "Linux",
                "machine": "x86_64",
                "platform": "Linux-5.7.8-200.fc32.x86_64-x86_64-with-fedora-32-Thirty_Two",
                "uname": [
                    "Linux",
                    "localhost.localdomain",
                    "5.7.8-200.fc32.x86_64",
                    "#1 SMP Thu Jul 9 14:34:51 UTC 2020",
                    "x86_64",
                    "x86_64"
                ],
                "version": "#1 SMP Thu Jul 9 14:34:51 UTC 2020",
                "memory": [
                    16501542912,
                    12304453632,
                    25.4,
                    3137052672,
                    4970901504,
                    5530898432,
                    4516229120,
                    699699200,
                    7693889536,
                    740323328,
                    739254272
                ],
                "cpucount": 8,
                "loadavg": [
                    0.7,
                    0.77,
                    0.73
                ],
                "cpu_percent": 7.1,
                "hostname": "localhost.localdomain",
                "inet": "192.168.1.63"
            },
            "User-agent": "PycURL/7.43.0.5 libcurl/7.69.1 OpenSSL/1.1.1g-fips zlib/1.2.11 brotli/1.0.7 libidn2/2.3.0 libpsl/0.21.0 (+libidn2/2.3.0) libssh/0.9.4/openssl/zlib nghttp2/1.41.0"
        },
        "status": true
    }
}

```
_--30--_


