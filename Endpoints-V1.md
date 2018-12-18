* single check endpoint

    `/v1/check/[CHECK_NAME]`

    `curl -fv http://localhost:8199/v1/check/google`

* status of all checks (succeeds when all checks succeed)
   
    `/v1/status`
   
    `curl -fv http://localhost:8199/v1/status`