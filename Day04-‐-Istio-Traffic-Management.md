
```bash
```

```bash
$ curl -v -H "Host: istio-lab.cch.com" -H "role: qa" http://istio-lab.cch.com:9080/hello/info
* Host istio-lab.cch.com:9080 was resolved.
* IPv6: (none)
* IPv4: 192.168.153.132
*   Trying 192.168.153.132:9080...
* Connected to istio-lab.cch.com (192.168.153.132) port 9080
> GET /hello/info HTTP/1.1
> Host: istio-lab.cch.com
> User-Agent: curl/8.5.0
> Accept: */*
> role: qa
>
< HTTP/1.1 200 OK
< content-length: 128
< content-type: application/json;charset=UTF-8
< x-envoy-upstream-service-time: 3
< date: Sat, 26 Jul 2025 09:45:01 GMT
< server: istio-envoy
<
* Connection #0 to host istio-lab.cch.com left intact
{"ip":"10.42.1.5","hostname":"istio-helloworld-v2-79cf466784-nzhx2","timestamp":"2025-07-26T09:45:01.513695","version":"v0.0.2"}
```