# General schema
```
server:
  listen_on: HOST(string){:PORT(int)}

checker:
  interval: TIME_DURATION(string) [10s]

checks:
  CHECK_NAME:
    type: http|dial|command
    interval: TIME_DURATION(string) [checker.interval]
    options(string -> any)
```

## Options
* http

    `url: URL(string)`

* dial

```
    protocol: tcp|udp [tcp]
    address: HOST(string){:PORT(int)}
    timeout: TIME_DURATION(string) [10s]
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

checker:
  interval: 10s

checks:
  google:
    type: http
    url: http://google.com
  rabbit:
    type: dial
    address: 127.0.0.1:5672
  echo:
    command: echo "hello world!"
    interval: 1m
```