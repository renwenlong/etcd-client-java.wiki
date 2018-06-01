1.etcd集群
2.实例注册，netty连接池实现长连接心跳
3.注册格式（json）
{
"action": "get",
"node": {
"key": "/engine-servers-test",
"dir": true,
"nodes": [
{
"key": "/engine-servers-test/10.xx.xx.xx:8082",
"value": "{\"host\":\"10.xx.xx.20\",\"weight\":5,\"port\":8082}",
"expiration": "2018-06-01T09:19:34.342491Z",
"ttl": 2,
"modifiedIndex": 11163160,
"createdIndex": 11163160
}
],
"modifiedIndex": 22572,
"createdIndex": 22572
}
}
