# ur-proxies

ur.io (bringyour) HTTPS 代理列表，一行一个，`#` 之后是备注（client_id / network / 落地 / 出口 IP）。

由 `ur-proxy/chain.py` 自动生成并推送，每次批量变更后更新。

```
https://<edge>.bringyour.com:7155  # client_id network Country(cc) 1.2.3.4
```

代理可直接用于 HTTP(S) 代理：`curl -x <url> https://api.ipify.org`
