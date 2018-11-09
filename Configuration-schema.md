# General schema
```
server:
  listen_on: HOST(string):PORT(int)

checks:
  CHECK_NAME:
    type: http|tcp
    options(string -> any)
```

## Options
* http

    `url: URL(string)`

* tcp

    `address: HOST(string):PORT(int)`

## Examples
```
server:
  listen_on: 127.0.0.1:8199

checks:
  google:
    type: http
    url: http://google.com
  rabbit:
    type: tcp
    address: 127.0.0.1:5672
```