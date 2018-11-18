# General schema
```
server:
  listen_on: HOST(string):PORT(int)

checks:
  CHECK_NAME:
    type: http|dial
    options(string -> any)
```

## Options
* http

    `url: URL(string)`

* dial

```
    protocol: tcp|udp [tcp]
    address: HOST(string):PORT(int)
    timeout: SECONDS(int) [10]
```

## Examples
```
server:
  listen_on: 127.0.0.1:8199

checks:
  google:
    type: http
    url: http://google.com
  rabbit:
    type: dial
    address: 127.0.0.1:5672
```