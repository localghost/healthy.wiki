# General schema
```
server:
  listen_on: HOST(string){:PORT(int)}

checks:
  CHECK_NAME:
    type: http|dial|command
    options(string -> any)
```

## Options
* http

    `url: URL(string)`

* dial

```
    protocol: tcp|udp [tcp]
    address: HOST(string){:PORT(int)}
    timeout: SECONDS(int) [10]
```

* command

```
    command: echo "free form run through shell"
    command:
      - echo
      - "exec form"
    shell: bash [sh]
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
  echo:
    command: echo "hello world!"
```