# General schema
```
server:
  listen_on: HOST(string){:PORT(int)}

checker:
  interval: INTERVAL(time_duration_string) [10s]

checks:
  CHECK_NAME:
    type: http|dial|command|swarm
    interval: INTERVAL(time_duration_string) [checker.interval]
    options(string -> any)
```

## Options
* http

    `url: URL(string)`

* dial

```
    protocol: tcp|udp [tcp]
    address: HOST(string){:PORT(int)}
    timeout: TIMEOUT(time_duration_string) [10s]
```

* command

```
    command: echo "free form run through shell"
    command:
      - echo
      - "exec form"
    shell: bash [sh]
```

* swarm ([#26](/localghost/healthy/issues/26))
```
    Host: HOST(string){:PORT(int)}|UNIX_SOCKET_PATH(string) [unix:///var/run/docker.sock]
    Version: API_VERSION(string) [auto]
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
    timeout: 5s
    interval: 30s
  echo:
    command: echo "hello world!"
    interval: 1m
```