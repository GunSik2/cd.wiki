
* **Check available resources**

```curl -s http://192.168.3.22:8080/api/v1/workers | jq -r ".[0].resource_types[].type" | sort```

* monitoring

```fly -t t intercept -p hello-busybox -j hello-busybox ps -ef```

* set default target

```fly --target 'http://ci.example.com' sync```