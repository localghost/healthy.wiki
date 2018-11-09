```
server:
  port: LISTEN_PORT(int)
  address: LISTEN_ADDRESS(string)

checks:
  CHECK_NAME:
    type: http
    url: URL(string)
  CHECK_NAME:
    type: tcp
    address: HOST(string):PORT(int)
```