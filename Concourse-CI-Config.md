
* **Check available resources**

```curl -s http://192.168.3.22:8080/api/v1/workers | jq -r ".[0].resource_types[].type" | sort```

* set default target
```fly --target 'http://ci.example.com' sync```